# The cw context engine

`cw` runs Claude Code agents (planner, workers, reviewer) on tickets. For each request, the context engine builds a **seed**: the 15 files most likely to matter, with their functions and line ranges, plus up to 3 similar finished tickets, all within 2,500 tokens. The seed goes into the first prompt of the planner, or of the worker on a direct ticket.

- Indexing and ranking use no LLM. The one model call is a Haiku sketch (about $0.0005).
- Embeddings run locally through Ollama.
- A failure never stops a ticket; it becomes a `Context:` warning.
- The index lives in `~/.cw/projects/<project>/context.sqlite3`, never in the repo.

## Why

On the 13-ticket baseline ($9.04), the reviewer took 47%, workers 29% and the planner 25%. Review cost was cut separately. The engine targets two other costs:

- **Exploration:** the planner greps a large repo, starting from a static map of at most 250 lines.
- **Memory:** workers' notes were appended to `CLAUDE.md`, which every agent loads on every run.

## Index

The index is a catalogue of the code **at one commit**, the ticket's base. It never reads uncommitted files, because the seed must describe what the ticket starts from.

### 1. Listing files by blob

`git ls-tree -r -z <commit>` runs in the project folder. That gives project-relative paths, which matters when the project sits in a subfolder of its repository. Each entry carries its **blob SHA**, git's hash of the file's exact content.

**What is kept:** files with code extensions (`.py`, `.swift`, `.js`, `.ts`, `.jsx`, `.tsx`, `.go`, `.rs`, `.java`).

**What is dropped:**
- ignored folders (`.venv`, `node_modules`, `build`, …);
- the project's protected paths, matched the same way the guard hook matches them;
- files over 400 KB, measured with `git cat-file --batch-check`.

A blob the index has already seen was parsed before, at any path and any commit, so it is skipped. New blobs are read through one `git cat-file --batch` process. After the first build an update therefore reads only the files that tickets changed, and an old commit costs almost nothing to index, which the eval relies on.

A `snapshot(path, blob)` table maps the current commit's paths to blobs, and `meta.indexed_commit` records which commit that is.

### 2. Chunking with `ast`

Python files are parsed with the standard library's `ast` module, which is deterministic and takes milliseconds per file.

**Chunks:**
- one `file` chunk per file: the module docstring and the top-level names;
- one chunk per top-level function, async function and class;
- one chunk per method, named `Class.method`.

Each chunk stores:
- its full signature, rebuilt from the AST, including positional-only, keyword-only, `*args` and `**kwargs` parameters;
- its line range and the first line of its docstring;
- its source, cut to 6,000 characters.

**Three lists per file, which later become the graph:**
- **definitions:** the names the file defines;
- **references:** every name and attribute it uses, without dunders;
- **imports:** dotted module names, with relative imports resolved against the file's package.

A file that fails to parse keeps only its `file` chunk. Other languages also get only a `file` chunk (the first 6,000 characters) and identifier references. They have no definitions or imports, so they have no graph edges.

### 3. Keyword terms

Each chunk's name, signature, docstring and source become search terms:

- Identifiers are lowercased and kept whole, and also split at `_` and at camelCase boundaries.
- Stop words and terms shorter than 2 characters are dropped.

```
format_amount_minor StatementExporter
→ format_amount_minor, format, amount, minor, statementexporter, statement, exporter
```

The terms go into an SQLite FTS5 table with `tokenize = "unicode61 tokenchars '_'"`. FTS5's default tokenizer splits on `_`, so `transfer_funds` would match a plain `transfer` and keeping the whole name would do nothing. With `_` as a token character, the whole identifier is one term and the parts are added beside it.

### 4. Vectors

**Model:** `qwen3-embedding:8b-q8_0`, served by a local Ollama over HTTP (`POST /api/embed`). It is Apache 2.0 licensed and runs no remote code.

**What is embedded:** each chunk, with a short header in front of its source:

```
path: app/services.py
symbol: OrderService.get_order(self, order_id: int) -> OrderResponseModel
doc: Get one order.
<source>
```

**How the vectors are made and stored:**
- **Cut and renormalise:** the model returns 4,096 values. cw keeps the leading 1,024 and scales the vector to unit length, which needs 4× less storage. Similarity is then a dot product.
- **Cache key:** the vector is stored under `sha256` of its text, per `model@dimensions`.
  - An unchanged function keeps its vector even when the file around it changed.
  - Switching the model or the dimensions re-embeds everything and never mixes old and new vectors.
- **Context length:** Ollama's `num_ctx` is set to 8,192 so long chunks aren't silently cut.

**Search** loads the vectors into one numpy matrix and computes `matrix @ query`, with no vector database. 20,000 chunks × 1,024 float32 values is about 80 MB.

### 5. Ticket records

When a ticket finishes, cw writes a record without any LLM:
- title and request;
- the first 1,200 characters of the plan;
- the files the ticket itself changed;
- the workers' notes (at most 5 per ticket);
- the review findings left open at merge.

Each record gets FTS5 terms and one vector (title, request, plan excerpt and notes). Records are the project memory that replaced `CLAUDE.md` notes: they come back only when a new request is similar. They are never rewritten by an LLM, and a rebuild keeps them.

### 6. When the index updates

| Moment | What happens |
|---|---|
| Ticket start | Update to the base commit. New chunks are embedded only when 20 files or fewer lack vectors, so a ticket waits at most a minute or two. Above that, cw skips embedding and warns you to run `cw context build`. |
| First ticket on a project | Parse only, with no embeddings. Keywords, paths, history and the graph work immediately. |
| Ticket finish | Update to the base branch's tip, then store the record and its vector. The record is stored even if the update fails, because its notes exist nowhere else. |
| `cw context build` | Embed everything missing, with progress shown. Ctrl+C keeps the batches already done. |

All updates run under the project's lock.

## Seed

`build_seed` in `context_search.py` turns a request into a seed. For the same index, request and sketch, the output is always the same.

### 1. HyDE sketch

HyDE embeds a hypothetical answer instead of the question. Here the answer is a guess at the code change.

**The run:**
- **Agent:** `context-sketcher`, on Haiku, 1 turn.
- **Input:** the request, the stack name and the project's folder names two levels deep.
- **Isolation:** its only tool is structured output, it gets no rules or plugins, and it runs in an empty temporary folder, so it can't read the repo. A normal agent run would cost about 9k tokens of rules and have every tool.
- **Output:** up to 5 likely paths, up to 10 symbol names, and 10–20 lines of plausible code.

**How the output is used:**
- The paths and names are added to the keyword query, so a guessed name that really exists will match.
- The code is embedded as a document and searched as its own channel, **next to** the request, never instead of it. Rewritten queries can lose exact names and error strings.

The sketch costs about $0.0005 and runs once per ticket. Its seed is stored, so a replacement planner session or an escalation from worker to planner reuses it.

### 2. Query terms

The request's terms come first, then the sketch's paths and names, deduplicated and capped at 60. Each term is quoted, so user text can't inject FTS5 syntax, and the terms are joined with `OR`. For example, the rename ticket's request produced 70 terms, which were cut to 60.

### 3. Five ranked lists of files

Each channel ranks files independently. A file's place in a chunk-based channel is the place of its best chunk.

| Channel | How it scores | What it finds |
|---|---|---|
| Lexical | FTS5 BM25 over chunk terms, top 60 chunks. BM25 scores a match higher when more query words match and when the words are rare. | Code that uses the request's own names |
| Path | Number of words shared between the query terms and the file path | `services/statements.py` for "statements" |
| Dense | Dot product of the request's vector, phrased with Qwen3's query instruction, against every chunk vector; top 60 | Code that does what is described, in other words |
| HyDE | Dot product of the sketch's vector, embedded as a document, against every chunk vector; top 60 | Code that looks like the change |
| History | Finished tickets ranked by FTS5 and by vector, the two rankings fused by RRF; the top 3, then the files they changed that still exist | Files that changed together before |

History only sees tickets that finished **before** this ticket started.

### 4. Fusion (Reciprocal Rank Fusion)

```
score(f) = Σ over channels c of  w_c / (60 + rank_c(f))      rank starts at 1, every w_c = 1.0
```

- **Ranks, not scores:** only positions count, so a BM25 score and a cosine similarity never need a common scale.
- **Agreement wins:** a file 3rd in three lists scores 3/63 ≈ 0.048, while a file 1st in one list scores 1/61 ≈ 0.016.
- **Nothing to learn:** there are no trained parameters, which suits an evaluation set this small.

### 5. Dependency graph

The graph is built at search time from the index's definitions, references and imports, over **all** snapshot files.

- **Names:** for each name file A uses that *n* files define, the edge A → each of them gets 1/*n*. A common name like `save` splits its weight, so it doesn't connect everything.
- **Imports:** an import of A that resolves to file B adds 2.0 to A → B.
- **No self-edges.**
- **Reverse edges:** every edge also runs backwards at 0.5 of its weight, so the callers of found code can rise, not only what it depends on.

### 6. Personalized PageRank

```
r(v) ← 0.15·p(v) + 0.85·[ dangling·p(v) + Σ_{u→v} r(u) · w(u,v) / out(u) ]
```

- **`p`:** the fused scores from step 4, normalised.
- **`dangling`:** the rank sitting on files with no outgoing edges, sent back through `p`.
- **When it stops:** after 30 iterations, or once the total change falls below 1e-9.
- **Implementation:** plain dictionaries, no networkx.

**In words:** a reader starts at a search hit and follows "uses / is used by" links. At each step there is a 15% chance they jump back to a hit, chosen by its fused score. The files where they spend the most time rank highest. A file no search found can therefore rise because the hits point to it.

### 7. Final fusion

The files are sorted by PageRank score, and that ranking is added to the fused scores as one more RRF channel. Ties are broken by path, and the top 15 files form the shortlist.

The graph only re-ranks. In the first design PageRank was the final order, and hub files that everything imports (`config.py`, `errors.py`) beat the files that really matched.

### 8. Rendering

- **Symbols:** for each file, the chunks a search matched come first, then its other top-level classes and functions in line order, up to 6.
- **Order and budget:** a folder outline, then the file blocks, then the similar tickets (each with up to 3 notes, and any open finding it left on a file in the seed). Everything fits within 2,500 tokens (4 characters per token) as whole blocks only.
- **Reserved space:** 500 tokens are kept for the tickets, so file blocks can't push out the notes.
- **Prompt:** the seed goes into the prompt under "Code likely relevant to this request", described as "a starting point, not a verdict". The planner's context pack may point only to lines it checked itself.

The seed is stored on the ticket as `context_seed`, and its file list as `seed_files`.

**Example (rename ticket, abridged):**

```
app/routes.py
  137-151  async def export_orders_csv(...) -> Response — Export all orders as a CSV file download.
  154-167  async def get_order(order_id: int, ...) -> OrderResponseModel — Get one order.
tests/test_main.py
  156-191  def test_export_orders_csv_lists_one_row_per_order_line(...) -> None
app/services.py
  85-175   class OrderService
Similar finished tickets: ...
```

The ticket changed exactly `app/routes.py` and `tests/test_main.py`, the seed's top two files.

## Failures

The engine is a helper, so nothing in it may stop a ticket. Errors from SQLite, the file system and cw itself are caught where the ticket calls the engine, and each one adds a `Context:` warning that `cw show` and FRIDAY display.

| Failure | What still works |
|---|---|
| No index yet | Keywords, paths, history and the graph. The warning asks for one `cw context build`. |
| Ollama down, model not pulled, timeout | Everything except the dense and HyDE channels. The warning gives Ollama's reason. |
| HyDE run fails | Everything except the HyDE channel |
| Index broken or locked | The planner gets the old repo map |

Only the commands you run yourself, such as `cw context build`, stop with an error, because there the index is the whole job.

## Results

### Offline eval (`cw context eval`)

The eval replays past changes and checks whether the files they really changed appear near the top of the seed.

**Samples:** finished tickets, or with `--from-commits N` the last N commits, using each commit message as the request.

**Leakage controls:**
- Each sample is scored against the code **at its base commit**, using a temporary snapshot table; the real index is never touched.
- History sees only tickets that finished earlier.
- Commits that cw tickets produced are skipped, since their records would give the answer away.
- Files the change created are left out, since no search can find a file that didn't exist yet.

**Metrics:** recall@k (the share of the truly changed files found in the top k) and MRR (1 / the rank of the first true file).

On this repository's 12 commits:

| Method | R@5 | R@10 | R@20 | MRR |
|---|---|---|---|---|
| lexical | 0.42 | 0.52 | 0.61 | 0.58 |
| + graph, forward edges only | 0.33 | 0.54 | 0.65 | 0.53 |
| + graph, with reverse edges | 0.44 | 0.56 | 0.65 | 0.57 |
| + dense | 0.45 | 0.55 | 0.66 | 0.61 |

- Embeddings add a little on top of keywords.
- The graph with forward edges only lowered the top 5, because it pushed dependencies above the matching files. Reverse edges fixed this.
- Twelve samples set a direction, but they are too few to tune the weights on.

### End-to-end replay

The same sequence of requests was run on a small FastAPI + PostgreSQL project (14 Python files), once with the old cw and once with this branch.

| | Old | New |
|---|---|---|
| Same 9 tickets | $8.70 | $6.49 |
| Same, without the one ticket whose input differed | $4.51 | $4.06 (−10%) |
| 5-hour usage window | 40 points | 32 points |

**Correctness:** the engine behaved correctly at every step.
- The indexed commit matched `main`.
- All 14 files were indexed, and every chunk had its vector.
- Each finished ticket had a record; the abandoned one correctly had none.
- Each seed listed exactly the tickets that had finished before it.
- No `Context:` warnings appeared.
- HyDE ran 8 times for $0.004 in total.

**Where the saving came from:** mostly the cheaper re-reviews. Planner and worker cost didn't change, because with 14 files the seed lists the whole repository and has nothing to prune.

**Speed:** about 1.5 chunks per second on a 32 GB Mac. 492 chunks took 330 s.

## Limits

- **Graph:** it covers Python only, and links by name, not by type. `obj.save()` links to every `save`, and dynamic calls leave no trace. Hub files can still rise; fusing the graph as one channel and adding reverse edges limit this, but don't remove it.
- **Non-code files:** compose files, `pyproject.toml`, README and `.env.example` are never indexed, so the seed can't point at them.
- **Scale:** the engine is unproven on a large repository. The next step is to run the same tickets with `cw benchmark` on a repo with thousands of files, against `main`.
- **First build:** a repo of 30,000 chunks needs hours with the 8B model. A smaller model (`qwen3-embedding:4b` or `:0.6b`) is a one-setting change, and the eval shows what quality it costs.
- **Untuned weights:** `graph_weight`, `history_weight` and the damping are defaults, not measured values.

## Sources

| Source | What it gave the design |
|---|---|
| Gao et al., HyDE, arXiv:2212.10496 | Search with a hypothetical answer (the code sketch) |
| Cormack, Clarke, Büttcher, SIGIR 2009 | RRF with k = 60 to combine rankings whose scores can't be compared |
| Robertson and Zaragoza, 2009 | BM25, FTS5's ranking function, for the keyword channel |
| Haveliwala, *Topic-Sensitive PageRank*, 2002 | PageRank that restarts at chosen nodes (the search hits) |
| Aider's repo map | A production precedent: PageRank over a definitions/references graph |
| RepoGraph; LocAgent | Repository graph structure helps find the code to change |
| CORE-Bench (June 2026) | The choice of Qwen3-Embedding-8B; rewritten queries lose exact names, so the raw request is always searched as well |
| *Evaluating AGENTS.md* (ETH Zurich, 2026) | Context files raise cost by more than 20% without better results, so notes moved to ticket records |
| Qwen3-Embedding model card | The query instruction template, and vectors that can be cut to fewer dimensions |

**Code:**
- `backend/src/cw/context_search.py`: `build_seed` reads top to bottom like the Seed section.
- `context_index.py`: the index and all of its SQL.
- `context_engine.py`: when the engine runs during a ticket.
- `backend/tests/test_context.py`: the tests.
