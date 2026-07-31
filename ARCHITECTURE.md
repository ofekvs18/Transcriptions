# Architecture — Hebrew Meeting Transcription & Summarization API

Companion to [PRD.md](PRD.md). **Status:** draft v1 · **Date:** 2026-07-31

---

## 1. Shape

One Python process. FastAPI serves the HTTP API; a background worker thread drains a job
queue backed by SQLite. Artifacts (audio, transcripts, summaries) are files on disk; SQLite
holds job rows and pointers to those files.

```
POST /jobs ──► SQLite job row (queued) ──► worker thread
                                             │
             ┌───────────────────────────────┼───────────────────────────────┐
             ▼               ▼               ▼               ▼               ▼
          ffmpeg          ASR           diarization      glossary          LLM
        normalize      faster-whisper   sherpa-onnx      correction     summarize
        → 16k mono      → segments      → speaker turns  → fixed terms   → JSON
             └───────────────────────────────┴───────────────────────────────┘
                                             │
                            merge → transcript.json + summary.json
                                             │
GET /jobs/{id} ◄──────────────── SQLite (done) + files
```

No message broker, no separate worker process, no Redis. One user, one machine, a handful of
jobs a day.
`ponytail: single in-process worker thread; the job table is the queue. If concurrency ever
matters, the same table becomes a real queue with a SELECT ... FOR UPDATE claim — nothing above
it changes.`

## 2. Stack

| Concern | Choice | Why |
|---|---|---|
| Language | Python 3.12 | The whole ASR/diarization ecosystem is Python. **3.12, not 3.13** — 3.13 wheels for ctranslate2/onnxruntime are the thing most likely to waste a day. Verify before pinning. |
| API | FastAPI + uvicorn | Swagger UI for free, which is the entire MVP interface. Pydantic gives schema validation for the summary templates. |
| ASR | **faster-whisper** (CTranslate2) with **`ivrit-ai/whisper-large-v3-turbo-ct2`** | int8 on CPU, no PyTorch. Decided, not provisional — this checkpoint already gives good results on real Hebrew audio. Model id stays a config value. |
| Diarization | **sherpa-onnx** offline speaker diarization (pyannote segmentation-3.0 ONNX + WeSpeaker embeddings) | The same model family Vibe uses on CPU. No PyTorch, no HuggingFace gated-model acceptance, fast enough on this CPU. |
| Audio prep | ffmpeg (subprocess) | Any container → 16 kHz mono WAV. **Not currently installed — prerequisite.** |
| LLM | One `summarize(prompt, schema) -> validated object` interface, two backends | See §7.1. Not a chat-completions wrapper — the contract is *validated JSON against a template schema*, because a summary that doesn't fit its schema is a failed job. |
| Storage | SQLite (jobs, metadata) + files on disk (audio, JSON artifacts) | Zero-setup, single-writer is fine for one worker. Postgres only when the org deployment needs concurrent writers. |
| Packaging | Docker | Proves the OpenShift path early. Models baked into the image or mounted as a volume — see §8. |

`ponytail: skipped Celery/Redis, Postgres, Alembic, and an ORM. Add Postgres + migrations at
the org deployment, not before; SQLite schema changes are a startup DDL statement until then.`

## 3. Pipeline

**1 · Normalize.** ffmpeg → 16 kHz mono WAV. Validate up front: unreadable audio fails the job
here with a clear message, not three stages later.

**2 · Transcribe.** faster-whisper, `language="he"`, VAD filter on, glossary terms passed as
the engine's bias hint (`initial_prompt` / `hotwords` — capped, so send the highest-value terms
only). Output: segments with `start`, `end`, `text`.

**3 · Diarize.** sherpa-onnx over the same WAV → speaker turns (`start`, `end`, `speaker_id`).
Runs independently of ASR; the two are merged by time overlap (assign each ASR segment the
speaker whose turn covers most of it).

**4 · Correct.** Fuzzy-match transcript tokens against the glossary and replace near-misses.
Every replacement is recorded in `corrections[]` on the transcript, so a wrong "fix" is
visible and reversible rather than silently baked in.
`ponytail: rapidfuzz over the glossary per segment; Hebrew morphology (prefixes ו/ה/ב/ל, construct
forms) will cause misses. Upgrade path is a normalizing tokenizer, only if real recordings show it matters.`

**5 · Name speakers.** Send the attendee list + the first N minutes of the speaker-labeled
transcript to the LLM; get back a `speaker_id → name` map with a confidence per mapping. Low
confidence stays `דובר 2`. `PATCH /jobs/{id}/speakers` overrides any mapping afterwards.

**6 · Summarize.** Load the meeting type's template → build a prompt from (transcript +
grounding material + glossary + template instructions) → request JSON → validate against the
template's Pydantic model. On validation failure, retry once with the errors appended; then
fail the job. A summary that doesn't fit its schema is not a summary.

Long transcripts that exceed the context window are chunked with a map-reduce pass
(summarize chunks → merge) — only implemented once a real meeting actually overflows.

## 4. Templates

One directory, one file per meeting type:

```
templates/
  debrief.yaml            # תחקור
  status.yaml             # סטטוס
  evaluation.yaml         # ועדת הערכה
  guidance.yaml           # ועדת הדרכה
```

Each file holds: `name`, `description`, `prompt` (Hebrew instructions), and `schema` (the
expected JSON shape). Adding a meeting type is a new file and nothing else — no code change,
no deploy of new logic. The evaluation template's `decision` field is an enum of exactly
`continue_evaluation | repeat_course | remove_from_course`, enforced at validation.

A caller-supplied outline is handled by a `custom` template whose prompt embeds the outline
and whose schema is permissive.

## 5. API surface

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/jobs` | Multipart: audio file + JSON metadata (type, title, date, attendees, grounding text, optional outline, optional `retention_days`). Everything the job needs comes with the request; omitted fields take server defaults. → `{job_id, status}` |
| `GET` | `/jobs/{id}` | Status, progress stage, error if failed |
| `GET` | `/jobs/{id}/transcript` | Segments with speaker, times, text, corrections |
| `GET` | `/jobs/{id}/summary` | Validated structured summary |
| `PATCH` | `/jobs/{id}/speakers` | `{"speaker_1": "דנה"}` — rename across the transcript |
| `GET` | `/jobs` | List/filter by date range, meeting type, title |
| `DELETE` | `/jobs/{id}` | Remove job row and all artifacts |
| `GET` | `/templates` | Available meeting types and their schemas |
| `GET` | `/health` | Liveness + model-loaded state |

Phase 2 adds `POST /jobs/{id}/chunks` (append audio during a live meeting), glossary CRUD, and
a **webhook callback** — a `callback_url` on the request, POSTed on completion with the job id
and terminal status. The job model already accommodates all three: a job stays in `receiving`
until closed, and a callback is one more request field plus one more terminal-state action.
`ponytail: no callback signing, no retry queue on day one — a single POST with a timeout, and
the caller can still poll if it never lands. Add retries when a missed callback actually hurts.`

## 6. Data model

```
jobs        id, status, stage, meeting_type, title, meeting_date, attendees(json),
            grounding_text, custom_outline, created_at, started_at, finished_at,
            expires_at, audio_expires_at, error, audio_path, transcript_path,
            summary_path, owner
```

Artifacts live at `data/jobs/{job_id}/` — `audio.wav`, `transcript.json`, `summary.json`.
Files, not blobs: they're large, and `DELETE` becomes a directory removal.

**Retention — two clocks.** The recording is the largest and most sensitive object in the
system and stops being useful once the transcript is verified. It therefore expires well
before the transcript and summary do.

| Clock | Field | Computed from | Purges |
|---|---|---|---|
| Audio | `audio_expires_at` | `finished_at` + `audio_retention_days` | The recording only. `audio_path` is set to `NULL`; the job stays fully readable. |
| Job | `expires_at` | `created_at` + `retention_days` | The whole job — row, transcript, summary. |

Both default from config and can be overridden per request. `audio_retention_days` must be
≤ `retention_days`; a request violating that is rejected at submit rather than silently
clamped. Audio counts from **`finished_at`, not submit** — a job sitting in `receiving` during
a live meeting (Phase 2 chunk-append) must not start expiring mid-meeting.

The worker runs both purges when it finds the queue empty — same code path as `DELETE`, one
extra branch for the audio-only case.
`ponytail: purge on worker idle, not a scheduler or cron sidecar. Worst case a job outlives its
retention until the next submit; on a single-user box that is not a real exposure. Once audio
lives in Azure Blob (§6.1) a lifecycle policy enforces the audio clock server-side and this
branch only has to null out the path.`

### 6.1 Artifact storage — one seam, local now, Azure Blob later

Container filesystems on OpenShift are ephemeral, so local disk is a **local-MVP-only**
choice, not a default that survives deployment. Azure Blob Storage is the target.

Nothing about that is built now. The one rule that applies from day one: **all artifact I/O
goes through a single module** — roughly `put(job_id, name, data)`, `get(job_id, name)`,
`delete(job_id)`. No `open()` calls scattered across the pipeline stages. Local writes to
`data/jobs/{job_id}/{name}`; the Azure implementation writes blob `jobs/{job_id}/{name}` in
one container. Same key, different backend.

`ponytail: a module, not an interface — one implementation, three functions, direct file calls
inside. It becomes an interface the day the second backend exists, and that is a rename plus a
config value, not a refactor. What would make it a refactor is filesystem access spread across
the ASR, diarization, and summarization stages.`

What Azure Blob changes when it lands (Phase 3, not now):

- **Retention moves server-side.** A blob lifecycle policy deletes audio after N days without
  the worker doing anything. The DB row and its `expires_at` still govern job metadata, but the
  large files — the part that actually matters for personnel data — expire on their own.
- **Encryption at rest becomes automatic**, closing the gap §9 currently records as accepted.
- **Streaming, not loading.** ffmpeg and faster-whisper want a file path. The Azure path
  downloads to a temp file, processes, uploads results, deletes the temp. Don't try to stream a
  60-minute WAV through the ASR model from a blob URL.
- **The audio clock moves server-side.** The two-tier retention in §6 is already the design;
  a blob lifecycle rule on the `jobs/*/audio.wav` prefix enforces the short audio clock without
  the worker running, leaving it only to null out `audio_path`.

Glossary: `data/glossary.json` — `[{term, aliases[], definition}]`, loaded at job start.
`ponytail: a file, not a table. It becomes a table when the API needs to edit it concurrently — Phase 2.`

## 7. Configuration

All via environment variables, `.env` for local:

```
ASR_BACKEND=local_whisper        # local_whisper | azure_openai
ASR_MODEL=ivrit-ai/whisper-large-v3-turbo-ct2
ASR_COMPUTE_TYPE=int8
LLM_BACKEND=anthropic            # anthropic | openai_compatible
LLM_BASE_URL=                    # openai_compatible only: LiteLLM proxy / Foundry endpoint
LLM_API_KEY=...
LLM_MODEL=...
DATA_DIR=./data
RETENTION_DAYS=90                # transcript + summary; 0 = keep forever
AUDIO_RETENTION_DAYS=14          # recording only, from finished_at; must be <= RETENTION_DAYS
```

## 7.1 LLM backends

"OpenAI-compatible" is a wire format, not a vendor — it is the right lingua franca for the
org path, and the wrong one for Anthropic.

| Backend | Used for | How it returns JSON |
|---|---|---|
| `anthropic` (native SDK) | Local MVP | `client.messages.parse(..., output_format=TemplateModel)` → `response.parsed_output`, a validated Pydantic instance. Enums (the `decision` field) are enforced by the API itself. |
| OpenAI-compatible | Org: LiteLLM proxy → Azure AI Foundry | `response_format` with a `json_schema`, validated client-side against the same Pydantic model. |

**Do not reach Anthropic through its OpenAI compatibility shim.** It exists for quick
evaluation, silently drops parameters, and does not carry structured outputs — which would
put the committee `decision` enum back on prompt-and-hope JSON parsing, exactly what §4 says
must fail the job instead. LiteLLM is a different case: speaking that format *is* its purpose,
and it routes onward to whatever the org has provisioned.

Template schemas must stay flat: no recursion, no `minLength`/`minimum` constraints. `enum`
and `const` are supported, which is all the committee decision needs.

`ponytail: two implementations of one method, ~15 lines each — the split is the wire format,
not the logic. The prompt, the schema, and the validation are shared.`

Both paths take the same stable prefix (glossary + template instructions + grounding material)
across every chunk of a long transcript, so mark it for prompt caching — it pays for itself
the moment a meeting needs more than one chunk.

Two backend enums and one interface each. No plugin registry, no dynamic import machinery.
`ponytail: the ASR interface has one implementation today. It exists only because the cloud
backend is a stated Phase-3 requirement — not speculation.`

## 8. Docker

Two-stage concern: the models are ~1.5–3 GB and must not be re-downloaded per build.

- Base image installs ffmpeg + Python deps.
- Models are **volume-mounted** from a host cache (`MODEL_DIR`), not baked in, so local
  iteration doesn't rebuild gigabytes. The OpenShift image can bake them in later, when
  immutability matters more than build time.
- `data/` is a volume — transcripts must survive container replacement.
- CPU-only image: no CUDA base, no torch. Keeps it small and matches the target hardware.

## 9. Risks

| Risk | Mitigation |
|---|---|
| Hebrew ASR quality insufficient on org-specific jargon | The chosen checkpoint is already validated on general Hebrew; jargon is what it won't know. That is exactly what the three glossary layers are for. Model id stays swappable if a better Hebrew checkpoint appears. |
| Diarization struggles with 6+ speakers, crosstalk, one microphone | Accepted. Rename endpoint is the escape hatch; recording quality is the real lever. |
| CPU throughput makes long meetings painful | Accepted, async. Phase-2 chunk-append is the real fix. Intel NPU/OpenVINO acceleration is a possible later optimization, not MVP. |
| LLM invents decisions in committee summaries | Grounding material + schema validation + the decision enum. Every summary field must be traceable to the transcript; the prompt says so explicitly. |
| Python 3.13 wheel gaps (ctranslate2, onnxruntime) | Pin 3.12. |
| Personnel data unencrypted on local disk | Documented gap. Closed by the Azure Blob move (§6.1) — encryption at rest is automatic there, and the lifecycle policy enforces retention without the worker. |
| Artifact I/O leaks into pipeline stages, making the Blob move a refactor | The §6.1 rule: one storage module, three functions, no `open()` outside it. Cheap now, expensive to retrofit. |

## 10. Build order

1. FastAPI skeleton + SQLite job table + worker thread + `/health`. Submit a job, watch it move
   through fake stages. **Prove the async machinery before touching a model.**
2. ffmpeg normalize + faster-whisper with the chosen checkpoint. Real transcript out, flat
   text, no speakers.
3. sherpa-onnx diarization + merge with ASR segments.
4. Glossary: ASR bias + fuzzy correction.
5. Templates + LLM summarization + schema validation. Start with `status.yaml` (simplest),
   then `evaluation.yaml` (the enum forces the validation path to be real).
6. Speaker naming via LLM + rename endpoint.
7. Archive: list/filter/delete + retention purge.
8. Dockerfile + compose with volumes.

Each step ends with something runnable. Steps 1–2 are the spine; everything after is additive.
