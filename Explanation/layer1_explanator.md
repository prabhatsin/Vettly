# Layer 1: The Big Picture

> Goal of this layer: know **what the project is, which programs run, how they talk, and where each part lives**, without reading any function in detail.
> After this file you should be able to draw the system on a napkin.

---

## 0. How to learn this repo, layer by layer

Go **outside-in**: start with the whole system, then follow the data in the order a real user creates it. Each layer builds on the one before it.

| Layer | Topic | What you learn | Main places to look |
|---|---|---|---|
| **1** | **Big picture** (this file) | What the product does, the running processes, the folder map | `README.md`, `docker-compose.yml`, `api/app/main.py`, `agent/interviewer.py` (top only) |
| 2 | Data model | The "nouns": User, Job, Application, Plan, Transcript, Report… and how they link | `api/app/models/`, `api/alembic/versions/` |
| 3 | API skeleton | How a request moves: router → service → repository → DB, plus auth/roles | `api/app/routers/`, `services/`, `repositories/`, `api/deps.py`, `core/security.py` |
| 4 | Interview preparation | Résumé upload → text extraction → Gemini builds a personalised question plan | `core/parsing.py`, `services/plan_generator.py`, `services/plan_prewarm.py`, `routers/plan.py` |
| 5 | The live voice interview | LiveKit room, the agent worker, the voice pipeline, stage handoffs, Redis state | `agent/` (all files), `core/livekit.py` |
| 6 | After the call | Transcript saved → scoring queue → worker → evidence-checked report | `routers/transcripts.py`, `services/scoring_*.py`, `app/worker.py` |
| 7 | Frontend | Pages for candidates and employers, how they call the API | `web/app/`, `web/lib/api.ts` |
| 8 | Extras and operations | Matching, offers/payments, notifications, status machine, Docker, tests, evals | `services/matching.py`, `payments.py`, `notifications.py`, `status_machine.py`, `Dockerfile`s, `tests/`, `evals/` |

Rule of thumb for every layer: **read the entry point first, then follow one happy-path request end to end, then look at the edge cases.**

---

## 1. What is this project? (one paragraph)

**Vettly** is an AI voice-interview platform.
An **employer** posts a job. A **candidate** applies and uploads a résumé. The system reads the résumé and the job description and prepares custom questions. The candidate then has a **live voice call in the browser with an AI interviewer named "Iris"**. After the call, the transcript is scored against a rubric, and **every score is backed by a real quote** from what the candidate said. The employer sees the report.

---

## 2. The two users

| User | What they do |
|---|---|
| **Candidate** | Register → browse jobs → apply with a PDF résumé → take the voice interview |
| **Employer** | Register → post jobs → see applicants → read scored reports with quotes → shortlist / reject / offer |

---

## 3. The moving parts (what actually runs)

When the whole system is running you have **3 programs you write + 3 infrastructure services + some external AI APIs**.

```
                         ┌────────────────────────┐
   Browser (candidate /  │  web/  (Next.js)       │
   employer)  ─────────▶ │  the UI                │
                         └───────┬──────────┬─────┘
                       HTTP/JSON │          │ WebRTC audio
                                 ▼          ▼
                 ┌──────────────────┐   ┌──────────────────┐
                 │ api/ (FastAPI)   │   │ LiveKit server   │
                 │ the backend      │   │ (media server)   │
                 └──┬─────┬─────────┘   └────────┬─────────┘
                    │     │                      │ joins the room
                    │     │                      ▼
                    │     │             ┌──────────────────┐
                    │     │  fetch plan │ agent/ (Iris)    │
                    │     │◀────────────│ voice AI worker  │
                    │     │  post       └───┬──────────────┘
                    │     │  transcript     │ live interview state
                    ▼     ▼                 ▼
             ┌──────────┐ ┌─────────────────────┐
             │ Postgres │ │ Redis               │
             │ records  │ │ live state + queue  │
             └──────────┘ └─────────┬───────────┘
                    ▲               │ scoring jobs
                    │     ┌─────────▼──────────┐
                    └─────│ api worker         │
                          │ (python -m         │
                          │  app.worker)       │
                          └────────────────────┘
```

### Your code (3 programs)

1. **`api/` — FastAPI backend.** The "brain" of the business logic: users, jobs, applications, résumé parsing, interview plans, transcripts, reports, offers. Entry point: `api/app/main.py`, which just registers all the routers.
2. **`api/app/worker.py` — background scoring worker.** Same codebase as the API but a separate process. It waits on a Redis queue, and when an interview finishes it scores the transcript with Gemini and saves the report.
3. **`agent/` — Iris, the LiveKit voice agent.** A separate Python process. When a candidate joins an interview room, this worker joins too, fetches the question plan from the API, and runs the conversation. Entry point: `agent/interviewer.py` (`entrypoint()`).

Plus **`web/`** — the Next.js frontend (also mirrored in a separate repo).

### Infrastructure (`docker-compose.yml`)

| Service | Role |
|---|---|
| **PostgreSQL 16** | Permanent records: users, jobs, applications, plans, transcripts, reports |
| **Redis 7** | Fast, temporary stuff: live interview progress, the scoring job queue, live notifications |
| **LiveKit server** | Carries real-time audio between the browser and the agent |

### External AI services

| Service | Used for |
|---|---|
| **Google Gemini** | Building the question plan, scoring the transcript, résumé/job embeddings |
| **Cerebras LLM** | Iris's "thinking" during the live call (fast, which matters for voice) |
| **Gnani STT / TTS** | Speech-to-text and text-to-speech (Indian English) |
| **Silero VAD** | Detects when someone is speaking (runs locally) |

---

## 4. The one main journey (follow this and you understand 80%)

1. **Employer posts a job** → stored in Postgres.
2. **Candidate applies and uploads a PDF résumé** → API extracts the text.
3. **API asks Gemini to create an interview plan** (about 8–10 questions: résumé checks, technical, behavioral).
4. **Candidate clicks "Start interview"** → API gives the browser a LiveKit room token.
5. **Iris (the agent) joins the room**, fetches the plan from the API, and talks to the candidate:
   `mic audio → VAD → STT → LLM → TTS → speaker`
6. The interview has **3 stages, each a separate agent**: **Screener → Technical → Behavioral**. They hand off to each other on the same call. Progress is saved in Redis, so a dropped call can resume.
7. **Call ends** → agent posts the transcript to the API → API puts a scoring job on the Redis queue.
8. **Worker scores** each rubric criterion with Gemini, **checks that every quote really appears in the transcript**, and saves a report with a recommendation (`hire` / `maybe` / `no_hire` / `insufficient_data`).
9. **Employer opens the report** in the dashboard.

---

## 5. Folder map (what lives where)

```
api/                      FastAPI backend
  app/main.py               entry point: creates the app, adds the routers
  app/routers/              HTTP endpoints (thin: accept the request, call a service)
  app/services/             business logic (plan generation, scoring, matching, payments…)
  app/repositories/         database queries (routes never write SQL directly)
  app/models/               SQLAlchemy tables
  app/schemas/              Pydantic request/response shapes
  app/core/                 shared helpers: security/JWT, LiveKit tokens, PDF parsing, storage, events
  app/db/                   DB engine and session
  app/worker.py             background scoring worker
  alembic/                  database migrations (schema history)
  tests/                    pytest tests

agent/                    Iris, the voice interviewer
  interviewer.py            entry point: voice pipeline + the 3 stage agents
  prompts.py                what Iris is told to do
  interview_tools.py        tools the LLM can call (next question, follow-up, end stage…)
  interview_state.py        live progress stored in Redis
  interview_timer.py        time limit / wrap-up
  plan_client.py            fetches the plan from the API
  session_data.py           per-call data shared between stages
  tests/                    tests for state and tools

web/                      Next.js frontend
  app/                      pages: jobs, applications, interview/[id], employer, login, register
  lib/api.ts                calls to the backend

docker-compose.yml        Postgres + Redis + LiveKit for local dev
scripts/docker_up.py      helper to start the stack
system-design/            architecture diagram (Excalidraw)
evals/                    notes on evaluating AI behavior (future work)
Improvements/             personal notes
PROJECT_WALKTHROUGH.md    a long, detailed walkthrough (good for later layers)
PRODUCTION_READINESS.md   notes on what is needed for production
```

---

## 6. Three design ideas to keep in mind

These explain *why* the code is shaped the way it is. You will see them again in later layers.

1. **Layered backend: router → service → repository → model.** Each layer has one job. This is the pattern for Layer 3.
2. **Postgres for records, Redis for hot state.** Anything permanent goes to Postgres. Anything live or temporary (interview progress, queues, notifications) goes to Redis.
3. **Handoff during the call, orchestrator for scoring.** During the call, only one stage agent talks at a time and passes control directly to the next (no extra delay). After the call, one coordinator sends the transcript to a scorer per rubric criterion and merges the results.

---

## 7. Layer 1 checklist

You are done with Layer 1 when you can answer these without looking:

- [ ] What are the two user types, and what does each do?
- [ ] Name the 3 programs in this repo that you would start, and what each one does.
- [ ] Why are there both Postgres and Redis?
- [ ] What does the LiveKit server do, and what does the agent do?
- [ ] What are the 3 interview stages?
- [ ] How does a transcript turn into a report? (which process, which queue)

**Next: Layer 2 — the Data Model.** Open `api/app/models/` and learn the tables and how they connect (User → Job → Application → Plan / Transcript / Report).
