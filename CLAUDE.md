# CLAUDE.md

Companion to [ARCHITECTURE.md](ARCHITECTURE.md) and [PRD.md](PRD.md). Read those for the "why" —
this file is the "how to work in this repo."

## 1. Commands

Venv is `.venv/`, Python 3.12 (pinned — see §3). All commands assume repo root.

| Task | Command |
|---|---|
| Dev server | `.venv/Scripts/python.exe -m uvicorn app.main:app --reload` (app/main.py lands at build step 1 — see ARCHITECTURE.md §10) |
| Full test suite | `.venv/Scripts/python.exe -m pytest` |
| Single test file | `.venv/Scripts/python.exe -m pytest tests/test_sanity.py` |
| Single test function | `.venv/Scripts/python.exe -m pytest tests/test_sanity.py::test_sanity` |
| Lint | `.venv/Scripts/python.exe -m ruff check .` |
| Format check | `.venv/Scripts/python.exe -m ruff format --check .` |
| Format (apply) | `.venv/Scripts/python.exe -m ruff format .` |

No separate worker-process command — the worker is a thread started inside the FastAPI process
(ARCHITECTURE.md §1). Starting the dev server starts the worker.

## 2. Directory map

```
app/            FastAPI app, worker thread, pipeline stages, storage module. Scaffold only today
                (__init__.py) — fills in per the build order in ARCHITECTURE.md §10.
templates/      One YAML file per meeting type: debrief.yaml, status.yaml, evaluation.yaml,
                guidance.yaml. Adding a meeting type = new file here, no code change (§4).
data/           Runtime artifacts, gitignored except .gitkeep. jobs/{job_id}/audio.wav,
                transcript.json, summary.json live here locally; glossary.json is the global
                term list. This whole tree is a local-MVP stand-in for Azure Blob (§6.1) —
                nothing outside the storage module may read/write into it directly.
tests/          pytest suite.
```

No `src/` layout, no `services/`, no `lib/` split — one `app/` package until the code inside it
actually demands more structure.

## 3. Conventions and forbidden practices

These come directly from ARCHITECTURE.md's decisions and its `ponytail:` notes — they are
deliberate constraints, not oversights. Don't "fix" them without re-reading the section cited.

**Runtime**
- Python **3.12, not 3.13** (§2) — ctranslate2/onnxruntime wheel gaps. Don't bump the pin without
  verifying wheels exist first.
- Single in-process worker thread; the SQLite job table **is** the queue (§1). No Celery, no
  Redis, no second process.
- SQLite via stdlib `sqlite3`, no ORM, no Alembic (§2). Schema changes are a startup DDL
  statement. Don't add Postgres or a migration tool before the org deployment actually needs
  concurrent writers.

**Artifact storage**
- All artifact I/O — audio, transcript, summary — goes through **one module**: `put(job_id,
  name, data)` / `get(job_id, name)` / `delete(job_id)` (§6.1). Never call `open()` on a job
  artifact path from the ASR, diarization, correction, or summarization stages directly. This is
  the seam that makes the future Azure Blob swap a config change instead of a rewrite.
- Glossary is a file (`data/glossary.json`), not a table, until Phase 2 needs concurrent edits
  (§6).

**LLM backends**
- Exactly one interface — `summarize(prompt, schema) -> validated object` — with exactly two
  implementations: `anthropic` (native SDK, `messages.parse` → `response.parsed_output`) and
  `openai_compatible` (`response_format` json_schema, validated client-side) (§7.1). No plugin
  registry, no dynamic backend loading.
- **Never** call Anthropic through an OpenAI-compatibility shim — it drops structured outputs,
  which breaks the `decision` enum validation in §4. This is a hard rule, not a style preference.
- Template schemas stay **flat**: no recursion, no `minLength`/`minimum`. Only `enum`/`const` for
  constraints (§7.1).
- `ASR_MODEL` and all backend selection stay config values (env vars), never hardcoded (§7).

**Job/data model naming**
- Job status stages are exactly: `queued → transcribing → diarizing → summarizing → done |
  failed` (§3, §5). Don't invent alternate stage names.
- Meeting type template files are lowercase, matching the type: `debrief.yaml`, `status.yaml`,
  `evaluation.yaml`, `guidance.yaml`, plus the special `custom` type (§4).
- The evaluation template's `decision` field is exactly one of `continue_evaluation |
  repeat_course | remove_from_course` — enforced at schema validation, never at prompt level
  (§4).
- Two retention fields, two different clocks: `audio_retention_days` (from `finished_at`) and
  `retention_days` (from `created_at`) (§6). `audio_retention_days` ≤ `retention_days` is
  rejected at submit — never silently clamped.

**Correction behavior**
- Every glossary fuzzy-correction is recorded in `corrections[]` on the transcript (§3 step 4).
  Never overwrite transcript text silently — a "fix" must stay visible and reversible.

**Retention purge**
- Purge runs when the worker finds the queue empty — same code path as `DELETE`, not a cron
  job or scheduler (§6). Don't add a scheduler dependency for this.

**General**
- No dependency, abstraction, or interface for a single implementation "for later" — see the
  `ponytail:` notes throughout ARCHITECTURE.md. The two-backend LLM split and the one-backend
  ASR interface are the only sanctioned exceptions, because Phase 3 cloud backends are a stated
  requirement, not speculation.
