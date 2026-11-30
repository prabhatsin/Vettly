# Layer 3: The API Structure

> Goal of this layer: understand **how one HTTP request travels through the backend**, from the browser to the database and back.
> Layer 1 = which programs run. Layer 2 = what they store. **Layer 3 = how the API reads and writes that data.**
> Every later layer (plan generation, the live interview, scoring) goes through this same path, so you learn it once here.

Where to look:
- `api/app/main.py`: creates the app and registers all routers
- `api/app/routers/`: the HTTP endpoints
- `api/app/services/`: the business rules
- `api/app/repositories/`: the database queries
- `api/app/schemas/`: Pydantic shapes for requests and responses
- `api/app/api/deps.py`: login and role checks
- `api/app/core/security.py`: password hashing and JWT
- `api/app/config.py`: settings from `.env`
- `api/tests/conftest.py`: how tests swap out the real database and LLMs

---

## 1. The four-step path every request follows

```
  Browser / agent
       │  HTTP request (JSON, file upload, headers)
       ▼
┌──────────────┐  checks input against   ┌──────────────┐
│   ROUTER     │ ──────────────────────▶ │   SCHEMAS    │  Pydantic: what may come in,
│ routers/*.py │ ◀────────────────────── │ schemas/*.py │  what is sent back
└──────┬───────┘                         └──────────────┘
       │ calls with plain Python objects (User, UUID, data)
       ▼
┌──────────────┐
│   SERVICE    │  business rules: "job must be open", "you can't apply twice",
│ services/*.py│  "only the job's owner may see applicants". Raises Python exceptions.
└──────┬───────┘
       │ calls
       ▼
┌──────────────┐
│  REPOSITORY  │  the ONLY place that runs queries: select / add / commit / lock
│repositories/ │
└──────┬───────┘
       ▼
┌──────────────┐
│ MODELS + DB  │  Layer 2
└──────────────┘
```

**Each step has one job:**

| Step | Knows about HTTP? | Knows about SQL? | Example |
|---|---|---|---|
| Router | **Yes**: URLs, status codes, `HTTPException` | No | `routers/applications.py` |
| Service | No | No | `services/application.py` |
| Repository | No | **Yes** | `repositories/application.py` |
| Model | No | It *is* the table | `models/application.py` |

**Why split it this way?**
- Services can be reused outside HTTP. The scoring **worker** and the **status machine** call services and repositories directly, with no router involved.
- Tests can check business rules without dealing with HTTP details.
- If a query changes, only the repository changes.

### How errors move back up

Services raise **plain Python exceptions**. Only the router turns them into HTTP status codes:

```python
# service
if self.applications.get_by_job_and_candidate(job_id, candidate.id):
    raise AlreadyApplied()

# router
except AlreadyApplied:
    raise HTTPException(status.HTTP_409_CONFLICT, "You already applied to this job")
```

The same mapping is used everywhere:

| Code | Meaning | Example exception |
|---|---|---|
| 400 | Bad input | `InvalidResume` (not a PDF, over 5 MB) |
| 401 | Not logged in or bad token | `get_current_user` fails, `InvalidCredentials` |
| 403 | Logged in but not allowed | wrong role, `NotJobOwner`, bad internal key |
| 404 | Not found, **or not yours** | `JobNotFound`, `ApplicationNotFound` |
| 409 | Conflicts with the current state | `AlreadyApplied`, `EmailAlreadyRegistered`, `InvalidTransition`, `PaymentConflict` |
| 422 | Fails schema validation | FastAPI does this automatically from Pydantic |
| 502 | An outside service (LLM) failed | `PlanGenerationFailed` |

Note: when a candidate asks for **someone else's** application, they get **404, not 403** (`ApplicationService.get_for_candidate`). That way the API doesn't reveal that the application exists.

---

## 2. Login and roles

### 2a. Register and log in (`routers/auth.py` → `services/auth.py` → `core/security.py`)

```
POST /auth/register  {email, password, role}  → hash the password (Argon2 via pwdlib) → save the user
POST /auth/login     {email, password}        → verify the password → return a JWT
GET  /auth/me        (Bearer token)           → return the logged-in user
```

- `RegisterRequest` requires a valid `EmailStr` and a password of 8–128 characters.
- The **JWT** payload is `{"sub": user_id, "role": role, "exp": now + 60 min}`, signed with `JWT_SECRET` (HS256).
- A JWT is **signed, not encrypted**. Anyone can read it, so nothing secret goes in it.

### 2b. Protecting a route (`api/deps.py`)

Two dependencies do all the work:

```python
def get_current_user(credentials = Depends(HTTPBearer()), db = Depends(get_db)) -> User:
    # decode the JWT → get the user id from "sub" → load the user from the DB → or 401

def require_role(*roles):
    def checker(user = Depends(get_current_user)) -> User:
        # user.role not in roles → 403
    return checker
```

A route only has to declare who it is for:

```python
def apply_to_job(..., candidate: User = Depends(require_role(UserRole.candidate))):
```

The role in the token is only for convenience. `get_current_user` **always reloads the user from the database**, so the database is the source of truth.

### 2c. Three kinds of caller

| Caller | How it proves who it is | Used by |
|---|---|---|
| **Browser user** | `Authorization: Bearer <JWT>` | almost all routes |
| **Agent worker** (Iris) | `X-Internal-Key: <INTERNAL_API_KEY>` header, checked with `secrets.compare_digest` in `require_internal_key` | `/internal/...` routes: fetch the plan, post the transcript |
| **Payment provider** | Signed webhook body (`PAYMENT_WEBHOOK_SECRET`) | `/webhooks/payments` (Layer 8) |

The agent isn't a user, so it doesn't log in. It shares a secret key with the API instead. The `/internal/` prefix in the URL marks these routes.

---

## 3. Dependency injection (`Depends`)

FastAPI's `Depends(...)` does three different jobs in this codebase:

1. **One database session per request.** `db: Session = Depends(get_db)`. `get_db()` opens a session, `yield`s it to the route, and closes it when the request ends.
2. **Login and roles.** As in section 2.
3. **Swappable outside services.** Anything that calls an LLM or Redis is wrapped in a tiny factory function:

   ```python
   def get_plan_generator() -> PlanGenerator: ...      # routers/plan.py      (Gemini)
   def get_scoring_enqueue(): return ScoringQueue().enqueue   # routers/employer.py (Redis)
   def get_embedder(): return GeminiEmbedder()         # routers/employer.py  (Gemini)
   def get_plan_prewarm(): return prewarm_plan         # routers/applications.py
   ```

   Routes take these as `Depends(get_...)`. **Tests replace them** with fakes through `app.dependency_overrides`, so the test suite never calls Gemini or needs a worker.

**Background tasks:** `BackgroundTasks` runs work *after* the response is sent. When a candidate applies, `prewarm_plan` starts generating the interview plan in the background, so the plan is usually ready by the time the interview starts (Layer 4).

---

## 4. One request end to end: "candidate applies to a job"

`POST /jobs/{job_id}/apply` (multipart upload with a `resume` file)

```
1. ROUTER  routers/applications.py → apply_to_job()
   ├─ Depends(require_role(candidate))   → JWT checked, must be a candidate, else 401/403
   ├─ Depends(get_db)                    → session opened
   ├─ job_id: uuid.UUID                  → not a valid UUID? 422 automatically
   └─ calls ApplicationService(db).apply(candidate, job_id, resume)

2. SERVICE services/application.py → apply()
   ├─ JobRepository.get_by_id(job_id)          → missing or job.is_active == False → JobNotFound
   ├─ ApplicationRepository.get_by_job_and_candidate → already exists → AlreadyApplied
   ├─ core/storage.py save_resume(resume)       → ≤ 5 MB, starts with "%PDF",
   │                                              saved as uploads/<random-uuid>.pdf
   ├─ core/parsing.py extract_text(filename)    → résumé text (pypdf)
   └─ ApplicationRepository.create(...)          → INSERT + commit
        └─ IntegrityError (two requests at the same moment hit the unique
           constraint) → rollback → AlreadyApplied

3. ROUTER again
   ├─ maps exceptions: JobNotFound→404, AlreadyApplied→409, InvalidResume→400
   ├─ background.add_task(prewarm, application.id)   → plan starts generating
   └─ returns the Application → converted by response_model=ApplicationResponse
```

**Two things to notice:**

- **The duplicate check happens twice.** First the service checks the database. Then the database's unique constraint `(job_id, candidate_id)` catches the race where two requests pass the first check together. The service check gives a clear error, and the constraint guarantees correctness.
- **`ApplicationResponse` leaves fields out on purpose.** It has no `resume_path`, `resume_text` or `resume_embedding`. The server's file paths and internal data never go to the browser. With `from_attributes=True`, Pydantic reads the fields straight from the SQLAlchemy object.

There's also no "create" schema for applying. The job id comes from the URL, the candidate from the token, and the file from `UploadFile`.

---

## 5. Map of all routers

Registered in `main.py`, in this order:

| Router | Prefix | Who calls it | What it's for |
|---|---|---|---|
| `health.py` | `/health` | anyone, monitoring | Checks that Postgres and Redis respond |
| `auth.py` | `/auth` | anyone | Register, login, `/me` |
| `jobs.py` | `/jobs` | employer to write, any logged-in user to read | Create, list, `/mine`, get, update, **close** (soft delete: `is_active=False`) |
| `applications.py` | — | candidate / employer | Apply with a résumé, my applications, a job's applicants, **interview token** (LiveKit room token, Layer 5) |
| `transcripts.py` | `/internal/...` + public | agent / users | Agent posts the transcript (queues scoring if `ended`); users read a transcript |
| `plan.py` | `/internal/...` | agent | Get or create the interview plan (Layer 4) |
| `employer.py` | `/employer` | employer | Ranked candidates, report, replay, rescore, rubric, matches, must-haves, status history, shortlist, reject, offer, fund the offer |
| `candidate.py` | `/candidate` | candidate | List offers, accept, decline |
| `notifications.py` | — | users | List, mark as read, `/events/stream` (live SSE stream) |
| `webhooks.py` | `/webhooks` | payment provider | Payment status updates |
| `fake_provider.py` | `/fake-provider` | dev / tests | Pretends to be the payment provider and sends webhooks |

Each router has a matching service (and usually a repository) with the same name: `employer.py` → `EmployerService`, `HiringService`, `MatchingService`, `PaymentService`, and so on.

**Where status changes happen** (from Layer 2's status machine):
- `applied → interviewed`: `services/transcript.py` (when the agent saves a transcript)
- `interviewed → scored`: `services/scoring_runner.py` (in the worker)
- employer moves (shortlist, reject, offer): `routers/employer.py` → `HiringService` → `ApplicationStatusService`
- `offered → declined` when an offer expires: `services/hiring.py`

---

## 6. Config (`api/app/config.py`)

- `Settings(BaseSettings)` reads the **root `.env`** (`parents[2]`, so it works from any folder). `extra="ignore"` skips keys like `POSTGRES_USER` that the class doesn't declare.
- A single `settings` object is imported everywhere.
- **Required** (no default, so the app won't start without them): `database_url`, `redis_url`, `jwt_secret`, `livekit_api_key`, `livekit_api_secret`, `internal_api_key`, `google_api_key`.
- **Has a default:** token lifetime (60 min), `upload_dir`, `cors_origins` (`localhost:3000`), the Gemini model names, the matching weights (0.6 interview / 0.4 similarity), offer expiry (7 days), the webhook secret.
- `main.py` adds **CORS** middleware using `settings.cors_origins`, so the Next.js frontend on another port or domain can call the API.

---

## 7. Tests (`api/tests/conftest.py`)

The tests show how each endpoint is meant to work. The setup shows the design:

| Fixture | What it does | Why |
|---|---|---|
| `engine` (once per run) | Creates all tables in a **separate test database** (`TEST_DATABASE_URL`) | Real Postgres, so constraints and locks behave as in production |
| `db` (each test) | Opens a connection, **starts a transaction, rolls it back** at the end | Every test starts clean, and it's fast |
| `client` | `TestClient(app)` with `dependency_overrides` for `get_db`, `get_plan_prewarm` and `get_scoring_enqueue` | Routes use the test session; nothing calls Gemini or Redis |
| `temp_upload_dir` | Points `settings.upload_dir` to a temp folder | Uploaded PDFs don't pile up in `uploads/` |
| `published` | Replaces `events.publish` with a list | Tests can check which notifications were sent, without Redis |

To learn an endpoint, read its test first (for example `tests/test_applications.py`), then the router.

---

## 8. Layer 3 checklist

- [ ] Name the four steps a request goes through and the one job of each.
- [ ] Why do services raise Python exceptions instead of `HTTPException`?
- [ ] What do `get_current_user` and `require_role` each check, and what code does each return on failure?
- [ ] How does the agent authenticate with the API, and why not with a JWT?
- [ ] Why does asking for someone else's application return 404 and not 403?
- [ ] In "apply to a job", why is the duplicate check done twice?
- [ ] Why are the LLM and queue wrapped in `get_...()` functions? Who replaces them?
- [ ] What does `BackgroundTasks` do in the apply route?
- [ ] How does each test start with a clean database?

**Next: Layer 4, interview preparation.** Follow what happens after the apply route: `core/parsing.py` (PDF → text), `services/plan_prewarm.py` (the background task), `services/plan_generator.py` (Gemini with a structured output schema) and `routers/plan.py` (how the agent fetches the plan through `/internal/`).
