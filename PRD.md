# PRD — Hebrew Meeting Transcription & Summarization API

**Status:** draft v1 · **Date:** 2026-07-31 · **Owner:** ofekvs18@gmail.com

---

## 1. Problem

Meetings today are captured by hand. Someone types notes instead of participating, or an
extra person is invited purely to scribe. Notes are inconsistent, and summarizing them is a
second manual pass. Off-the-shelf transcription tools are not an option: they handle Hebrew
poorly, and they know nothing about organizational terminology — unit names, course names,
role acronyms, internal jargon — so their output needs more correction than it saves.

## 2. What we're building

A **local-first HTTP API** that takes meeting audio (plus optional grounding material) and
returns two things:

1. A **verbatim Hebrew transcript** with named speakers and timestamps.
2. A **structured summary**, shaped by the meeting's type or by a caller-supplied outline.

Transcripts and summaries are stored and retrievable. Another internal application consumes
the API and keeps the summary; the transcript stays here.

There is no user interface. Swagger UI (auto-generated) is the interface for the MVP.

## 3. Users

| Phase | User | Auth |
|---|---|---|
| MVP | One operator running the server on their own PC | None. Model API keys via env |
| Later | Organization users | Org SSO / OIDC, on Azure + OpenShift |

Nothing in the MVP may assume single-user *forever* — records carry an owner field — but no
account system is built now.

## 4. Meeting types

The type determines the summary schema. Types are **data, not code**: adding one is a new
template file.

### 4.1 תחקור — Debrief
Structured investigation format with defined questions. Participants reconstruct events,
analyze what happened, and derive follow-up actions.
**Output:** timeline of events · findings per investigation question · root causes ·
action items (owner, due date) · open questions.

### 4.2 סטטוס — Status
Each participant brings their own topic: progress, current problems, blockers, next steps.
**Output:** per-topic block (owner, progress, problems, blockers, next steps) · cross-cutting
risks · action items.

### 4.3 ועדת הערכה — Trainee evaluation committee
Reviews a trainee's full history since the start of the course: what happened, what they
still struggle with, a complete status picture.
**Output:** trainee identity · history summary · strengths · persistent difficulties ·
committee discussion · **decision (enum, exactly one):** `continue_evaluation` |
`repeat_course` | `remove_from_course` · justification · conditions/follow-up.
The enum is validated — a summary that doesn't resolve to one of the three is a failed job,
not a vague paragraph.

### 4.4 ועדת הדרכה — Guidance / selection committee
Identifying candidates for command and leadership roles. Interview-like, includes simulations
and assessment exercises.
**Output:** candidate · role considered · per-exercise/simulation assessment · evaluator
opinions · recommendation · reservations.

### 4.5 Custom
Caller supplies a free-text outline; output follows that outline.

## 5. Core MVP features

1. **Submit job** — upload audio/video + metadata (meeting type, title, date, attendee list,
   optional grounding text, optional custom outline, optional retention). Everything the job
   needs arrives with the request; anything omitted falls back to a configured default.
   Returns `job_id` immediately.
2. **Async processing** — poll `GET /jobs/{id}` for `queued → transcribing → diarizing →
   summarizing → done | failed`. Jobs survive a server restart.
3. **Hebrew transcription** — local Whisper, Hebrew-tuned model, timestamped segments.
4. **Speaker diarization + naming** — voices separated, then mapped to the supplied attendee
   list by the LLM using self-introductions and context. Best-effort, and correctable:
   a rename endpoint sets `Speaker 2 → "דנה"` across the transcript.
5. **Organizational glossary** — a global term list applied in three places: as a bias hint to
   the ASR engine, as fuzzy post-correction on the transcript, and as context to the
   summarization LLM. MVP: a single file on disk. API-editable in a later version.
6. **Grounding material** — text supplied with the job constrains the summary to reality:
   correct names, correct terms, what the meeting was actually about.
7. **Templated summarization** — meeting type selects a template; the LLM returns JSON
   validated against that template's schema.
8. **Archive** — retrieve any past job by ID; list and filter by date, type, and title.
9. **Delete + two-tier retention** — remove a job and its artifacts on demand. Each job also
   carries two retention clocks supplied with the request (defaults from config):
   - **`audio_retention_days`** — short. The recording is deleted once the transcript has had
     time to be checked; the job stays fully readable afterwards.
   - **`retention_days`** — longer. Governs the transcript and summary; when it expires the
     whole job goes.

   Trainee records are personnel data. The recording is the most sensitive thing the system
   holds and the least useful once verified, so it should not be what lingers.

## 6. Later phases (explicitly not MVP)

| Phase | Feature |
|---|---|
| 2 | Chunk-append: client uploads audio chunks *during* the meeting; each is transcribed on arrival, diarization + summary run at the end on the whole recording. Cuts wall-clock wait without any streaming machinery. |
| 2 | Grounding material as `.docx` / `.pptx` / `.pdf` upload with text extraction |
| 2 | Glossary CRUD endpoints, replacing the flat file |
| 2 | Webhook callback on job completion, as an alternative to polling — the consuming app will likely want it |
| 3 | Grounding material by URL (SharePoint / Confluence fetch) |
| 3 | Cloud ASR + LLM backends (Azure AI Foundry / LiteLLM), org SSO, OpenShift deployment |
| 3 | **Azure Blob Storage for audio and artifacts** — required, not optional: OpenShift pod filesystems are ephemeral. Brings encryption at rest and server-side retention via blob lifecycle policy. Decide then whether audio is deleted on completion, keeping only the transcript. |
| 3 | Web frontend |
| ? | Full-text or semantic search across the archive |

## 7. Non-goals

- **No web frontend.** Swagger UI only.
- **No user accounts, roles, or auth system.** Org SSO arrives at deployment time.
- **No meeting bot** that joins Zoom/Teams calls. Audio arrives by upload.
- **No translation.** Hebrew in, Hebrew out.
- **No real-time captions.** Transcript appears when the job finishes, not as people speak.
- **No transcript editing UI** beyond the speaker-rename endpoint.
- **No multi-tenancy, billing, or quotas.**

## 8. Constraints

- **Hardware (MVP):** Intel Core Ultra 7 255H, 32 GB RAM, **no NVIDIA GPU**. All inference is
  CPU-bound. Expect ~15–30 min transcription + ~5–10 min diarization per hour of audio.
  This is accepted: jobs are asynchronous.
- **Language:** Hebrew, including RTL handling in stored text and JSON output.
- **Privacy:** trainee committees produce personnel records about named individuals. For the
  MVP, audio and transcripts stay on the local disk, unencrypted — an accepted, documented
  gap. The summarization LLM is the one component that may send text off-machine; it is
  configurable, and a fully local model must remain possible.
- **Portability:** every provider (ASR engine, LLM) sits behind an interface so the Azure /
  LiteLLM switch is configuration, not a rewrite.
- **Packaging:** Docker from day one, so the OpenShift path is proven early.

## 9. Success criteria

1. A 60-minute Hebrew meeting recording, submitted with an attendee list and glossary,
   returns a transcript whose organizational terms are correct and whose speakers are
   correctly named — without manual correction beyond the occasional rename call.
2. A trainee evaluation committee recording yields a summary with the correct decision enum
   and a justification a human reviewer accepts as accurate.
3. The consuming application can submit, poll, and retrieve a summary with no human in the loop.
4. Nobody attends a meeting solely to take notes.

## 10. Resolved decisions

- **ASR model:** `ivrit-ai/whisper-large-v3-turbo-ct2`. Already validated in practice on real
  Hebrew audio — no checkpoint bake-off needed. Swap remains a config value if that changes.
- **Retention:** carried on the request, not policy baked into the server, and split in two —
  a short clock for the recording and a longer one for the transcript and summary. Anything
  not supplied falls back to a server default. Who may delete becomes a real question only
  when org auth lands.
- **Delivery:** polling for the MVP. A webhook callback is expected to be needed — Phase 2,
  and the job model already accommodates it (a callback URL is just another request field).

## 11. Open questions

- **The two retention numbers.** Placeholders in config today: `AUDIO_RETENTION_DAYS=14`,
  `RETENTION_DAYS=90`. Neither is a recommendation — they exist so the code has something to
  read. Decide both before the first real ועדת הערכה is processed.

  The question to answer for audio is: *how long after a meeting might someone need to go back
  to the recording?* That's the window where a mis-transcribed term or a wrongly-attributed
  speaker still gets caught. Once that window closes the recording is pure liability. In
  practice it's days, not months — long enough for a normal review cycle, short enough that
  recordings of personnel decisions aren't sitting around.

- Should retention be *enforceable* — i.e. can a caller request "keep the audio forever" for a
  committee recording? On a local single-user MVP, no. At org deployment, probably not.
