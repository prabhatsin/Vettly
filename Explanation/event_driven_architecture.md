# Event-Driven Architecture (and where Vettly uses it)

> Goal: understand **what "event-driven" means**, and find the exact places in this repo where one part of the system reacts to something another part did, instead of being called directly.

Where to look:
- `api/app/core/events.py`: publishes live events to Redis Pub/Sub
- `api/app/routers/notifications.py`: the SSE endpoint that relays those events to the browser
- `api/app/services/notifications.py`: `notify()`, the one place that creates an event
- `api/app/services/scoring_queue.py`: the reliable Redis queue for scoring jobs
- `api/app/worker.py`: the consumer that scores interviews
- `api/app/routers/transcripts.py`: the producer that queues scoring
- `api/app/routers/webhooks.py`, `api/app/services/payments.py`, `api/app/core/fake_payments.py`: payment webhooks
- `api/app/services/status_machine.py`: the status-change audit log
- `agent/interviewer.py`: LiveKit job dispatch, turn hooks and shutdown callbacks

---

## 1. What is event-driven architecture?

There are two ways one part of a system can get another part to do something.

**Request-driven (direct call):** "Do this now and give me the answer." The caller waits.

```
  API ──── score_interview(id) ────▶ Scorer
      ◀─────── result ──────────────
  (the API is stuck until scoring finishes)
```

**Event-driven:** "This happened." The producer records or broadcasts a fact and moves on. Whoever cares reacts to it, when it is ready.

```
  API ── "interview 42 ended" ──▶ [ queue / channel ] ──▶ Worker scores it later
   │
   └─ returns 201 right away
```

### The vocabulary

| Term | Meaning | In Vettly |
|---|---|---|
| **Event** | A fact about something that already happened, named in the past tense | "interview ended", "offer funded", "payment succeeded" |
| **Producer** | The code that emits the event | Transcript endpoint, `NotificationService.notify()`, the payment provider |
| **Consumer** | The code that reacts to it | Scoring worker, SSE stream, payment webhook handler |
| **Broker / channel** | Where events wait or travel between them | Redis list (queue), Redis Pub/Sub channel, HTTP webhook |
| **Queue** (point-to-point) | Each event goes to exactly **one** consumer and is kept until handled | `scoring:queue` |
| **Pub/Sub** (broadcast) | Each event goes to **everyone listening right now**. Nobody listening = it is gone | `user:{id}` channels |
| **Webhook** | An event delivered as an HTTP POST from another system | `/webhooks/payments` |

### Why bother?

| Benefit | What it means here |
|---|---|
| **Decoupling** | The transcript endpoint doesn't know or care how scoring works. It just says "score this". |
| **Fast responses** | Scoring takes tens of seconds with Gemini. The agent's HTTP call returns immediately. |
| **Resilience** | If the worker crashes, the job is still in Redis and gets retried. |
| **Independent scaling** | Add more workers without touching the API (once R4 in `PRODUCTION_READINESS.md` is fixed). |
| **Real-time UX** | The browser is told about a new offer the moment it happens, with no polling. |

### What it costs

| Cost | What it means here |
|---|---|
| **Eventual consistency** | Right after an interview ends the report is `pending`. It becomes `done` later. |
| **Harder debugging** | One interview flows agent → API → Redis → worker → DB. You need correlation ids to trace it. |
| **Duplicates and lost events** | You must design for "delivered twice" (idempotency) and "never delivered" (retries, outbox). |
| **More moving parts** | Redis and a separate worker process must both be running. |

---

## 2. The big picture in Vettly

```
                          ┌───────────────────────────────┐
  Candidate joins room ──▶│ LiveKit dispatches a JOB      │  (pattern 5)
                          │ agent/interviewer.py          │
                          │  on_user_turn_completed hook  │
                          │  shutdown callbacks           │
                          └──────────────┬────────────────┘
                                         │ POST /internal/.../transcript  {ended: true}
                                         ▼
                          ┌───────────────────────────────┐
                          │ API  routers/transcripts.py   │
                          │  save transcript              │
                          │  status: applied → interviewed│──▶ application_status_events (pattern 4)
                          │  enqueue(application_id)      │
                          └──────────────┬────────────────┘
                                         │ LPUSH scoring:queue      (pattern 1: QUEUE)
                                         ▼
                          ┌───────────────────────────────┐
                          │ Worker  app/worker.py         │
                          │  BLMOVE → score with Gemini   │
                          │  status → scored, save report │
                          └───────────────────────────────┘

  Employer shortlists / offers ─┐
  Payment webhook arrives ──────┼─▶ NotificationService.notify()
  Candidate accepts / declines ─┘        │  1. INSERT notifications row
                                         │  2. PUBLISH user:{id}       (pattern 2: PUB/SUB)
                                         ▼
                                GET /events/stream (SSE) ──▶ browser

  Employer funds offer ──▶ fake provider ──HMAC-signed POST──▶ /webhooks/payments  (pattern 3)
```

There are five event-driven patterns. Each is explained below.

---

## 3. Pattern 1: the scoring queue (point-to-point, reliable)

**The event:** "This interview finished. Score it."

**Producer:** `api/app/routers/transcripts.py`. When the agent posts the transcript with `ended: true`:

```python
if data.ended:
    try:
        enqueue(str(application_id))
    except Exception:
        logger.exception("could not queue scoring for %s", application_id)
return {"saved": count}
```

The endpoint does **not** score. It drops an event in the queue and returns. A Redis failure is logged, not raised, so the transcript is never lost because of the queue.

The employer's "Rescore" button (`api/app/routers/employer.py:103`) is a second producer of the same event.

**Broker:** three Redis keys in `api/app/services/scoring_queue.py`:

| Key | Type | Purpose |
|---|---|---|
| `scoring:pending` | Set | Dedupe. An id already waiting is not queued twice. |
| `scoring:queue` | List | The waiting jobs |
| `scoring:processing` | List | Jobs a worker has taken but not finished |

**Consumer:** `api/app/worker.py`, a separate process (`python -m app.worker`).

```
enqueue:   SADD pending id  → if new: LPUSH queue id
reserve:   BLMOVE queue → processing      (blocks up to 5 s waiting for work)
   ... score ...
ack:       LREM processing id, SREM pending id
startup:   requeue_stale() moves everything in processing back to queue
```

Why this is "reliable":
- **`BLMOVE` is atomic.** The job moves from `queue` to `processing` in one step. If the worker dies mid-scoring, the id is still in `processing`, and `requeue_stale()` puts it back at the next start. This is **at-least-once delivery**.
- **Errors don't kill the loop.** `process()` catches every exception and saves the report as `status="failed"`, then acks.
- **Redis outages are survived.** The loop catches `ConnectionError`/`TimeoutError`, sleeps 2 s and retries.

Because delivery is at-least-once, the consumer must be safe to run twice for the same id. It is: `ReportRepository.save` overwrites the report for that application, and `system_advance` does nothing if the status has already moved.

---

## 4. Pattern 2: live notifications (Pub/Sub + Server-Sent Events)

**The events:** `shortlisted`, `rejected`, `offer`, `offer_expired`, `offer_accepted`, `offer_declined`, `offer_funded`, `payment_succeeded`, `payment_failed`.

**Producer:** every one goes through one function, `NotificationService.notify()` in `api/app/services/notifications.py`:

```python
row = self.repo.create(user_id, kind, message, data)          # 1. durable copy in Postgres
events.publish(user_id, {"type": "notification", ...})        # 2. live push via Redis
logger.info("EMAIL (dev) to user %s: %s", user_id, message)   # 3. stand-in for email
```

Callers: `services/hiring.py`, `services/candidate_offers.py`, `services/payments.py`.

**Broker:** Redis Pub/Sub, one channel per user: `user:{user_id}` (`api/app/core/events.py`). `publish()` is **best effort**: a Redis error is logged and swallowed, so a Redis outage never breaks the shortlist or offer request that triggered it.

**Consumer:** `GET /events/stream` in `api/app/routers/notifications.py`. It subscribes to the user's channel and turns each message into an SSE frame:

```
: connected
data: {"type":"notification","kind":"offer","message":"New offer for ..."}
: ping            ← sent every 15 s of silence so proxies keep the connection open
```

### Why both a DB row *and* a Pub/Sub message?

Pub/Sub is fire-and-forget. If the user's browser isn't connected at that moment, the message is gone. So:
- The **Postgres row** is the source of truth. `GET /notifications` always returns everything.
- The **Pub/Sub message** is only the "ding" for a user who happens to be online.

This is a common and correct pairing: *durable store + ephemeral push*.

### Why SSE and not WebSockets?

The traffic only goes one way (server → browser). SSE is plain HTTP, reconnects automatically in the browser's `EventSource`, and needs no extra protocol. The catch: `EventSource` can't send headers, so the JWT goes in the query string (security item S9 in `PRODUCTION_READINESS.md`).

> **Current gap:** no frontend page opens the `EventSource` yet. The backend is ready, but nothing in the UI consumes the stream (item U1).

---

## 5. Pattern 3: payment webhooks (events from another system)

This copies how Stripe works. Our API **never** decides a payment succeeded on its own. It only learns that from an event sent by the provider.

```
Employer clicks "Fund offer"
   │
   ▼
PaymentService.create_intent()      → payments row, status = pending
   │                                   (Idempotency-Key: clicking twice = one intent)
   ▼
Candidate/employer "pays" on the provider's page
   → POST /fake-provider/intents/{id}/confirm   (api/app/routers/fake_provider.py)
   → provider sends the webhook in a background task
   │
   ▼
POST /webhooks/payments   (api/app/routers/webhooks.py)
   1. verify HMAC-SHA256 signature over the RAW body   → 400 if wrong
   2. PaymentService.handle_event(event)
        - unknown intent            → log, ignore
        - status != pending         → ignore (duplicate or late delivery)
        - payment_intent.succeeded  → succeeded  (or refunded if the offer already closed)
        - payment_intent.payment_failed → failed
   3. notify() candidate and employer   → Pattern 2 kicks in
```

The ideas to learn here:
- **Authenticity:** the HMAC signature proves the event came from the provider. That's why the body is read as raw bytes before JSON parsing: the signature covers exactly those bytes.
- **Idempotent consumer:** `if payment.status != "pending": return`. Providers retry webhooks, so the same event can arrive twice. The second one does nothing.
- **Retrying producer:** `fake_payments.send_webhook` retries on 5xx, like a real provider.
- **Events chain:** the webhook consumer is itself a producer (`notify()`), so one external event fans out to live notifications for two users.

---

## 6. Pattern 4: the status-change log (an event record)

`api/app/services/status_machine.py` is the only place an application's status may change. Every move writes a row to `application_status_events`:

```
(application_id, from_status, to_status, actor_id, actor_role, note, created_at)
```

This is not a message bus, but it is the same idea: each change is stored as an **immutable fact that happened**, not just the latest value. That gives:
- a full audit trail ("who rejected this candidate, and when?"), served by the `/history` endpoint
- a timeline the UI can replay

The current `applications.status` column is the *state*. The events table is the *history of how it got there*. Fully event-sourced systems go one step further and derive the state from the events. Vettly keeps both, which is the simpler and more common choice.

The transition table also allows the `system` role to make some moves (`applied → interviewed`, `interviewed → scored`). Those moves are triggered by events from patterns 1 and 5, not by a user clicking a button.

---

## 7. Pattern 5: the voice agent is event-driven by nature

`agent/interviewer.py` runs on LiveKit Agents, which is built entirely around events.

| Event | Who emits it | What the agent does |
|---|---|---|
| **Job dispatched** | LiveKit server, when a candidate joins room `interview-{application_id}` | Starts `entrypoint(ctx)`. The agent never polls for interviews. |
| **User turn completed** | LiveKit's voice pipeline, when endpointing decides the candidate stopped talking | `on_user_turn_completed()` (line 132) runs guards: code-level skip detection, the follow-up limit, the "[continue]" filter |
| **Tool call** | The LLM | `interview_tools.py` updates the Redis state machine (next question, note, follow-up, end) |
| **Timer tick** | Background task `run_timer` | Wrap-up warning, then a hard stop at the time limit |
| **Shutdown** | LiveKit, when the room closes | Shutdown callbacks in order: `close_redis`, `stop_background`, `save_transcript` |

`save_transcript` is where the agent becomes a **producer** for the rest of the system: it POSTs the transcript with `ended: true/false`, which starts Pattern 1.

The browser is event-driven too: `web/app/interview/[id]/page.tsx` reacts to LiveKit `RoomEvent.TrackSubscribed`, `TrackUnsubscribed` and `Disconnected`.

---

## 8. Not quite event-driven: FastAPI `BackgroundTasks`

`api/app/routers/applications.py:49` and `:98` call `background.add_task(prewarm, application.id)` to generate the interview plan with Gemini after responding.

This *looks* event-driven ("react after the request"), but it has none of the guarantees:
- It runs **inside the API process**. If the API restarts, the task is lost.
- There is **no queue and no dedupe**, so two token requests mean two Gemini calls.
- There is **no retry**.

Compare this with Pattern 1, which survives crashes. Moving plan generation onto the worker queue is item R6 in `PRODUCTION_READINESS.md`.

---

## 9. Known weak spots (and what production systems do)

| Weak spot | Where | The standard fix |
|---|---|---|
| **Dual-write problem.** The transcript is committed to Postgres, then queued in Redis. A crash between the two = transcript saved, never scored. | `routers/transcripts.py` | **Transactional outbox:** write a `scoring_jobs` row in the same DB transaction, and have a relay push it to Redis. (R9) |
| **Non-atomic enqueue.** `SADD` then `LPUSH`. A crash between them leaves the id in `pending` forever, so it can never be queued again. | `scoring_queue.py:25` | Do both in one Lua script or `MULTI/EXEC`. (R4) |
| **Single-worker assumption.** `requeue_stale()` moves *all* processing jobs, including ones another live worker is busy with. | `scoring_queue.py:38` | Per-worker processing lists, or Redis Streams with consumer groups and `XAUTOCLAIM`. (R4) |
| **Missing event: "interview abandoned".** Interviews that end without `ended: true` never produce a scoring event. | `agent/interviewer.py` | A sweeper that emits the event after a timeout. (R2) |
| **Lost live events.** Pub/Sub drops messages for offline users. | `core/events.py` | Already handled by the DB row. For replay after reconnect, add SSE `Last-Event-ID` support backed by a Redis Stream. |
| **No event schema or versioning.** Events are ad-hoc dicts. | everywhere | Pydantic models per event type with a `version` field. |
| **No tracing across hops.** | everywhere | Put a `correlation_id` (for example `application_id` + `session_id`) in every event and log line. (O1) |

---

## 10. One-paragraph summary

Vettly is mostly a request/response API, with event-driven pieces where waiting would be slow or would couple services together. The **agent** reacts to LiveKit events and, at shutdown, emits "interview ended". The **API** turns that into a job on a **reliable Redis queue**, which a separate **worker** consumes with at-least-once delivery. Hiring and payment actions produce **notifications**, stored in Postgres and pushed live through **Redis Pub/Sub → SSE**. Payments are confirmed only by **signed, idempotent webhooks**. Every status change is recorded as an **immutable event row**. The main things missing for production are an outbox for the DB → Redis hand-off, multi-worker-safe queue semantics, and an "abandoned interview" event.
