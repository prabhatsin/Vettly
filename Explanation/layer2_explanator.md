# Layer 2: The Data Model

> Goal of this layer: know **every table, what one row means, and how the tables connect**.
> If Layer 1 was "which programs run", Layer 2 is "what do they store". Every later layer reads or writes these tables.

Where to look:
- `api/app/models/`: one file per table (SQLAlchemy 2.0 classes)
- `api/app/models/__init__.py`: imports every model so Alembic can see it
- `api/app/db/base.py`: `Base`, the parent class of every model
- `api/app/db/session.py`: the engine and `get_db()` (one session per request)
- `api/alembic/versions/`: 11 migrations, the history of how the schema grew
- `api/app/schemas/plan.py`, `schemas/scoring.py`: the shapes stored inside the JSONB columns

---

## 1. The whole model on one page

12 tables. Almost everything hangs off **Application**, which is "this candidate applied to this job".

```
                         ┌──────────────┐
                         │    users     │  role = candidate | employer
                         └──┬────────┬──┘
           employer_id      │        │      candidate_id
                ┌───────────┘        └─────────────┐
                ▼                                  │
         ┌──────────────┐                          │
         │     jobs     │                          │
         └──┬───────┬───┘                          │
   job_id   │       │ job_id (1:1, optional)       │
            │       ▼                              │
            │  ┌──────────┐                        │
            │  │ rubrics  │                        │
            │  └──────────┘                        │
            ▼                                      ▼
         ┌─────────────────────────────────────────────┐
         │               applications                  │  unique (job_id, candidate_id)
         │  resume_path, resume_text, status, ...      │
         └──┬────────┬─────────┬─────────┬────────┬────┘
            │1:1     │1:many   │1:1      │1:1     │1:many        1:1
            ▼        ▼         ▼         ▼        ▼              ▼
   interview_plans  transcript_  interview_  candidate_  application_   offers ──1:many──▶ payments
                    entries      reports     matches     status_events

         notifications ──▶ users   (separate: one row per message to a user)
```

**Read it like a story:** a *user* (employer) posts a *job* → a *user* (candidate) creates an *application* → the application gets a *plan* → the interview creates *transcript entries* → scoring creates a *report* → the employer may make an *offer* → the offer gets a *payment*. Every status change leaves a *status event*, and users get *notifications* along the way.

---

## 2. The tables, grouped by the journey

### A. Who and what: `users`, `jobs`, `rubrics`

| Table | One row means | Key columns |
|---|---|---|
| **users** (`user.py`) | One account | `email` (unique), `hashed_password`, `role` enum: `candidate` / `employer` |
| **jobs** (`job.py`) | One job posting by an employer | `employer_id → users`, `title`, `description`, `location`, `employment_type` enum (`full_time` / `part_time` / `contract`), `is_active`, `must_haves` (JSONB list) |
| **rubrics** (`rubric.py`) | Custom scoring criteria for one job | `job_id → jobs` (**unique**, so at most 1 per job), `criteria` (JSONB). **No row = the default rubric is used** (`DEFAULT_RUBRIC` in `services/scoring.py`) |

There is a single `users` table with a `role` column, not separate candidate and employer tables. Layer 3 shows how `role` is used to protect routes.

### B. The center: `applications`

| Column | Meaning |
|---|---|
| `job_id → jobs`, `candidate_id → users` | Who applied to what. **`UniqueConstraint(job_id, candidate_id)`**: a candidate can apply to a job only once |
| `resume_path` | Where the uploaded PDF is saved (`api/uploads/…`) |
| `resume_text` | Text extracted from the PDF (filled after upload) |
| `resume_embedding` | Vector for résumé–job matching (JSONB list) |
| `status` | Where the application is in the pipeline (see section 3) |

### C. Before and during the interview: `interview_plans`, `transcript_entries`

| Table | One row means | Key columns |
|---|---|---|
| **interview_plans** | The question plan for one application | `application_id` (**unique**, 1:1), `plan` (JSONB) |
| **transcript_entries** | **One spoken turn** in the interview | `application_id`, `seq` (turn number), `role` (who spoke), `text`. Unique `(application_id, seq)` |

Note: the transcript is **many rows**, one per turn, not one big blob. That is what lets a report point at "turn 7". A new interview **replaces** all entries for that application (`TranscriptRepository.replace_for_application`), so only the latest session is kept.

### D. After the interview: `interview_reports`, `candidate_matches`

| Table | One row means | Key columns |
|---|---|---|
| **interview_reports** | The scoring result for one application | `application_id` (unique), `status` (`pending` / `done` / `failed`), `overall_score` (indexed, for ranking), `recommendation`, `report` (JSONB, the full report), `rubric` (JSONB, a **copy of the criteria used**), `error` |
| **candidate_matches** | How well one application fits its job | `application_id` (unique), `job_id`, `match_score`, `interview_component`, `similarity`, `passed_filters`, `reasons` (JSONB). Recomputed on demand |

Why copy the rubric into the report? If the employer later edits the job's rubric, old reports still show the criteria they were actually scored with.

### E. Hiring and money: `offers`, `payments`

| Table | One row means | Key columns |
|---|---|---|
| **offers** | A job offer for one application | `application_id` (unique), `role_title`, `rate_amount` (whole units, e.g. 1500), `rate_period` (hour / month / year), `currency` (default INR), `start_date`, `expires_at`, `status` (`pending` / `accepted` / `declined` / `expired`), `created_by → users` |
| **payments** | Test-mode escrow money for an offer | `offer_id → offers`, `kind` (default `funding`), `amount`, `status` (`pending` / `succeeded` / `failed` / `released` / `refunded`), `idempotency_key` (unique), `provider` (default `fake`), `provider_intent_id` (unique). Unique `(offer_id, kind)` |

The two unique keys on `payments` stop double charges: the same request sent twice, or the same webhook delivered twice, can't create a second payment.

### F. History and messages: `application_status_events`, `notifications`

| Table | One row means | Key columns |
|---|---|---|
| **application_status_events** | **Audit log**: one status change | `application_id`, `from_status`, `to_status`, `actor_id → users` (nullable), `actor_role` (`employer` / `candidate` / `system`), `note` |
| **notifications** | One message to one user | `user_id`, `kind`, `message`, `data` (JSONB), `read_at` (null = unread) |

Both use `clock_timestamp()` instead of `now()` for `created_at`. In Postgres, `now()` is the same for the whole transaction, so two events in one transaction would get identical times. `clock_timestamp()` gives each row its real time, so the order is kept.

---

## 3. The application status machine

`applications.status` can't be set to just anything. `api/app/services/status_machine.py` defines which moves are allowed and **who** may make each one:

```
                 system            system           employer          employer
   applied ───────────▶ interviewed ───────▶ scored ────────▶ shortlisted ────────▶ offered
      │                     │                  │                  │                   │
      │ employer            │ employer         │ employer         │ employer          ├─ candidate ─▶ accepted
      ▼                     ▼                  ▼                  ▼                   └─ candidate/system ─▶ declined
   rejected              rejected           rejected           rejected               (system = offer expired)
```

- `ApplicationStatusService` is the **only** code that changes a status. It locks the row (`SELECT … FOR UPDATE`), checks the transition, writes the new status **and** a `status_events` row, then commits.
- "system" moves (applied → interviewed → scored) happen automatically when the transcript arrives and when scoring finishes.

---

## 4. What lives inside the JSONB columns

Several columns are JSONB (flexible JSON stored in Postgres). Their shape is enforced in Python by **Pydantic schemas**, not by the database.

**`interview_plans.plan`** (`schemas/plan.py → InterviewPlanData`)
```json
{ "questions": [
    { "category": "resume_verification | technical_depth | behavioral",
      "question": "…", "why": "why this question is being asked" }
] }
```
Rules: 8–10 questions, and every category must appear at least once.

**`rubrics.criteria` / `interview_reports.rubric`** (`schemas/scoring.py → Criterion`)
```json
[ { "key": "technical_depth", "name": "Technical depth", "description": "…",
    "levels": { "1": "…", "2": "…", "3": "…", "4": "…", "5": "…" }, "weight": 1.5 } ]
```
Default criteria: technical depth, problem solving, communication, and so on (`DEFAULT_RUBRIC`).

**`interview_reports.report`** (`schemas/scoring.py → Report`)
```json
{ "overall_score": 3.8, "recommendation": "hire | maybe | no_hire | insufficient_data",
  "advice_note": "…", "coverage": 0.9,
  "criteria": [ { "key": "…", "score": 4, "status": "ok | unverified | failed", "reason": "…",
                  "evidence": [ { "turn": 7, "quote": "exact words from the transcript" } ] } ],
  "strengths": ["…"], "concerns": ["…"] }
```
`evidence.turn` is the `seq` of a `transcript_entries` row. **This is how "every score links to a quote" works in the data.**

---

## 5. Patterns that repeat in every model

Once you spot these, every model file reads the same way:

| Pattern | Example | Why |
|---|---|---|
| UUID primary keys | `id = UUID, default=uuid.uuid4` | IDs can't be guessed and can be created without asking the database |
| `ForeignKey(..., ondelete="CASCADE")` | `applications.job_id` | Deleting a job deletes its applications, and everything under them, in the database |
| `ondelete="SET NULL"` for "who did it" columns | `offers.created_by`, `status_events.actor_id` | Deleting a user keeps the history but clears the link |
| `unique=True` on `application_id` | plans, reports, matches, offers | Makes the table **one-to-one** with applications |
| `index=True` on foreign keys | `jobs.employer_id` | Fast queries like "this employer's jobs" or "this application's transcript" |
| `created_at` / `updated_at` with `server_default=func.now()`, `onupdate` | most tables | The database fills in timestamps |
| Python `enum` + Postgres `Enum` | `UserRole`, `ApplicationStatus` | Only allowed values can be stored |
| Plain `String` statuses | `offers.status`, `payments.status`, `reports.status` | Simpler to change, but the database doesn't check the values |
| **No `relationship()`** | (anywhere) | Tables are linked only by foreign key columns. Joins are written by hand in the **repositories** (Layer 3) |

---

## 6. Database plumbing (brief)

- **`db/base.py`**: `class Base(DeclarativeBase)`. Every model inherits it, and all tables collect in `Base.metadata`.
- **`db/session.py`**: one `engine` per process (it owns the connection pool). `get_db()` gives each request its own session and closes it afterwards. `autoflush=False`, `expire_on_commit=False`.
- **Alembic**: `alembic upgrade head` creates and updates the tables. Migrations are a chain, each one pointing to the one before it.

### How the schema grew (migration order = build order)

| # | Migration | Added |
|---|---|---|
| 1 | `3912c23bef84` | users |
| 2 | `e17e16103ddb` | jobs |
| 3 | `025f7d60fa0b` | applications |
| 4 | `cd0405c57b02` | `resume_text` on applications |
| 5 | `cb293a29cf8c` | transcript_entries |
| 6 | `e6af81fc3255` | interview_plans |
| 7 | `ffd70758cc59` | rubrics + interview_reports |
| 8 | `c3a3e32616ab` | candidate_matches (+ embeddings, must_haves) |
| 9 | `de8eb88d3c64` | the status machine (rebuilds the status enum, adds status_events) |
| 10 | `1778aa5fcfe4` | offers |
| 11 | `0de559e37840` | notifications + payments |

This order is a good path for reading the models: it is the order the features were built.

---

## 7. Layer 2 checklist

- [ ] Why is `applications` the center of the model? Name 5 tables that point to it.
- [ ] Which tables are one-to-one with an application, and what enforces that?
- [ ] Why is the transcript stored as many rows (with `seq`) and not one text field?
- [ ] How does a score in a report point back to what the candidate said?
- [ ] What happens when a job has no `rubrics` row?
- [ ] Who may move an application from `scored` to `shortlisted`? From `applied` to `interviewed`?
- [ ] Why do `payments` have `idempotency_key` and `provider_intent_id` as unique columns?
- [ ] Why `clock_timestamp()` instead of `now()` for status events?

**Next: Layer 3, the API structure.** Follow one request (for example "candidate applies to a job") through `routers/applications.py` → `services/application.py` → `repositories/application.py` → these models, and see how `deps.py` checks login and role.
