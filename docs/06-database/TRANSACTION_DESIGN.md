# Transaction Design — Railway Ticket Booking System

**Status:** Approved — 2026-12-02
**Stage:** 6 (Database Engineering)
**Date:** 2026-12-02
**Companion to:** [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md)

---

## 1. Principles

1. **No network call inside a database transaction.** Gateway and provider calls
   take seconds and fail unpredictably. A transaction held across one of them
   exhausts the connection pool and turns a slow third party into an outage.
2. **Two transactions and a compensating step** is the default shape for any
   operation that touches an external system.
3. **The database decides, the application requests.** Seat uniqueness and
   money movement are enforced by constraints, not by careful code.
4. **Every externally-triggered write is idempotent at its boundary**, because
   the network will deliver the same message twice and it will not ask first.
5. **Append-only where truth matters.** `ledger_entry`, `booking_event`,
   `payment_event`, `audit_entry` accept inserts and nothing else.
6. **Fail closed on money.** If state is ambiguous, the booking is not confirmed
   and no ticket is issued. A delayed booking is recoverable; a double sale is
   not.

---

## 2. Concurrency model

| Concern | Setting |
| --- | --- |
| Default isolation | `READ COMMITTED` |
| Cross-row invariants | Constraints (exclusion, unique, check) — not isolation levels |
| Read paths (search, my bookings) | No locks; snapshot read |
| State transitions | `SELECT ... FOR UPDATE` on the `booking` row, then version check |
| Pool-mode inventory | `SELECT ... FOR UPDATE` on the pool row |
| Job claiming | `FOR UPDATE SKIP LOCKED` |
| Cross-process singleton jobs | `pg_try_advisory_lock` per job name |
| Serializable isolation | Not used. It would push retry logic into every request for invariants a constraint already enforces |

**Why not `SERIALIZABLE` everywhere.** It converts lock conflicts into
serialisation failures the caller must retry, and retries on a booking endpoint
are user-visible. A GiST exclusion constraint gives a stronger guarantee at the
exact point it is needed, with no retry storm.

**Why not Redis locks.** A distributed lock is a second source of truth that can
expire mid-operation, be lost on failover, or be held by a process that has
already stopped working. The database already has a lock that cannot be lost
while the transaction is alive: the row itself.

---

## 3. Booking state machine (authoritative)

```
DRAFT → PENDING_HOLD → AWAITING_PAYMENT → PAID → CONFIRMED → COMPLETED
              │              │            │
              ▼              ▼            ▼
           FAILED        EXPIRED      REFUNDED
                                 CANCELLED (from PAID/CONFIRMED)
```

Transitions are validated against an explicit allow-list. An IPN arriving for a
`DRAFT` booking is rejected and logged, not applied "helpfully".

Two rules make the machine safe rather than decorative:

- **Terminal states are terminal.** `CANCELLED`, `REFUNDED`, `FAILED` and
  `COMPLETED` accept no further transition. A late IPN against a cancelled
  booking raises an alert and moves no money.
- **Every transition writes a `booking_event`.** The `booking` row states where
  the booking is; the event log states how it got there. A status change without
  an event is a bug the reconciliation job will surface.

---

## 4. Transaction boundaries

| # | Operation | Transactions | External call | On failure |
| --- | --- | --- | --- | --- |
| T1 | Create booking | **TX1**: insert `booking` (`DRAFT`), `booking_item` rows, `idempotency_key` | — | Whole tx aborts; nothing exists |
| T2 | Acquire hold | **TX2a** on success: `PENDING_HOLD`, insert `hold` + `seat_occupancy(HELD)`. **TX2b** on failure: `FAILED` + event | Provider hold | TX2b marks failed; the passenger sees "seats changed", no money moved |
| T3 | Start payment | **TX3**: `AWAITING_PAYMENT`, insert `payment_intent(CREATED)`; **TX3b**: store `gateway_page_url`, `REDIRECTED` | Gateway initiate | Intent stays `CREATED`; retry allowed |
| T4 | Receive IPN | **TX4**: insert `payment_event(RECEIVED)` with unique `provider_event_key` | — | Duplicate key → return 200, do nothing |
| T5 | Validate IPN | **TX5**: apply outcome, transition booking, append `ledger_entry`, enqueue outbox | Gateway validation API | Event stays `RECEIVED`; sweeper retries |
| T6 | Fulfil | **TX6**: `CONFIRMED`, insert `ticket` + outbox; **TX6b** on failure: refund path | Provider confirm | `PAID` but unfulfilled → automatic refund (FR-406) |
| T7 | Quote cancellation | **TX7**: insert `cancellation(QUOTED)` with the fee and refundable amount shown | Provider eligibility | No quote stored; nothing shown, nothing changed |
| T8 | Accept cancellation | **TX8**: `cancellation(ACCEPTED)`, booking `CANCELLED`, insert `refund(PENDING)`, append reversal `ledger_entry`, enqueue outbox | Provider cancel | Nothing external yet; tx aborts cleanly |
| T9 | Submit refund | **TX9**: `SUBMITTED` + `provider_refund_trans_id` | Gateway refund API | Worker retries; after N attempts → `FAILED` + alert |
| T10 | Refund settled | **TX10**: `SETTLED`, booking `REFUNDED`, append ledger | Query refund status | Poll continues |
| T11 | Hold expiry | **TX11**: `EXPIRED`, release occupancy rows | Provider release | Sweeper retries |
| T12 | Account deletion | **TX12**: anonymise, revoke sessions, keep financial shell | — | Row-level, idempotent |

### 4.1 Why booking creation needs two transactions

```mermaid
sequenceDiagram
    autonumber
    participant W as Web
    participant A as API
    participant DB as PostgreSQL
    participant P as Provider

    W->>A: POST /bookings (Idempotency-Key)
    A->>DB: TX1 insert booking DRAFT + idempotency
    DB-->>A: booking_id
    Note over A,DB: TX1 commits — a crash here leaves a harmless DRAFT
    A->>P: hold(service, class, passengers)
    alt hold granted
        P-->>A: hold_ref, expires_at
        A->>DB: TX2a PENDING_HOLD + hold + occupancy(HELD)
        DB-->>A: ok
        A-->>W: 201 booking, payment redirect next
    else seats gone
        P-->>A: unavailable
        A->>DB: TX2b FAILED + booking_event
        A-->>W: 409 availability changed
    end
```

A single transaction cannot span this, and two transactions mean a crash can
land between them. That gap is created deliberately, and closed by the orphan
recovery job in §9 — not ignored.

### 4.2 Why IPN handling is three steps

```mermaid
sequenceDiagram
    autonumber
    participant G as SSLCOMMERZ
    participant A as API
    participant DB as PostgreSQL

    G->>A: POST ipn (unsigned, val_id)
    A->>DB: TX4 insert payment_event RECEIVED (unique key)
    alt duplicate
        DB-->>A: unique violation
        A-->>G: 200 OK (already known)
    else new
        DB-->>A: event_id
        A-->>G: 200 OK (fast)
        A->>G: GET validate(val_id)
        G-->>A: amount, currency, status
        alt amount matches
            A->>DB: TX5 PAID + ledger + outbox, event PROCESSED
        else mismatch
            A->>DB: TX5b event REJECTED, alert raised
        end
    end
```

The IPN is acknowledged **before** validation. If validation were inline, a slow
gateway would cause retries and duplicate deliveries — and the gateway is the
one component whose slowness we cannot fix. Acknowledging early and processing
asynchronously is the only shape that survives a provider incident.

### 4.3 Why cancellation is two transactions

T7 and T8 are separate because the provider quote is a network call and the
passenger must see the number before committing. The quote is stored at T7 so
that the amount later charged can be compared with the amount shown — the
cancellation analogue of `fare_snapshot`.

T8 is a single database transaction with no external call: booking status,
cancellation decision, refund intent and ledger reversal either all land or none
do. The provider cancellation call happens **before** T8, and if T8 then fails,
the provider has cancelled without our record — which is why T8 is written to be
retryable from the provider's cancellation reference, not from fresh input.

---

## 5. Idempotency

| Boundary | Key | Storage | Behaviour |
| --- | --- | --- | --- |
| Booking creation | Client `Idempotency-Key` + account | `idempotency_key` (`key`, `scope`, `request_hash`, `response_snapshot`) | Same key + same body → replay stored response. Same key + different body → `409` |
| IPN | `provider_event_key` (`val_id` or `tran_id:status`) | `payment_event` unique | Second insert is a no-op |
| Refund | `provider_refund_trans_id` unique per intent+reason | `refund` unique | Second request returns the existing refund |
| Cancellation | `cancellation_id` + partial unique on accepted | `cancellation` | Second accept returns the existing decision |
| Hold release | Provider hold ref | `hold.status` guard | Released twice is harmless |
| Outbox dispatch | `dedupe_key` | `outbox` unique | Enqueue twice, send once |

`request_hash` exists so that a client that reuses a key with a different body
is rejected rather than silently served a stale answer. That is a real bug
class, not a theoretical one.

**Idempotency is not deduplication.** Deduplication drops repeats; idempotency
guarantees the same final state whether the operation ran once or five times.
The schema implements the second, which is the stronger promise.

---

## 6. Locking order and deadlocks

Fixed acquisition order, applied everywhere:

```
booking → booking_item → seat_occupancy / class_pool_occupancy → ledger_entry
```

Rules:

- Never update two `booking` rows in one transaction.
- Never lock an occupancy row before its booking.
- Batch jobs process **one aggregate per transaction**, never a page.
- Transient failures (`40001` serialisation, `40P01` deadlock) retry up to 3
  times with jittered backoff; a persistent failure is an alert, not a loop.
- An exclusion-constraint violation (`23P01`) is **not** retried — it is a
  legitimate "seat already taken" answer and maps to `409`.
- A unique violation on `provider_event_key` is **not** an error — it is the
  replay path, and returns `200`.

The ordering rule matters because two transactions that lock the same rows in
different orders will deadlock under load, and the deadlock will appear only in
production. A documented order removes the class of bug rather than the instance.

---

## 7. Optimistic concurrency on `booking`

Every state transition does:

```sql
SELECT status, version FROM booking WHERE booking_id = $1 FOR UPDATE;
-- application checks the transition is allowed
UPDATE booking
   SET status = $2, version = version + 1, updated_at = now()
 WHERE booking_id = $1 AND version = $3;
```

`FOR UPDATE` serialises transitions on one booking. The `version` check catches
the case where a caller read the row earlier and acted on stale state outside
the lock. Zero rows updated means "someone else changed this booking" and the
operation is re-read, re-evaluated, or rejected — never blindly retried with the
old status.

**Why both.** `FOR UPDATE` alone protects within a transaction; `version` alone
protects against stale reads but allows lost updates under contention. Together
they make a state transition a compare-and-swap.

---

## 8. Preventing double booking, end to end

This is the question the whole design exists to answer. The short version:

> **The provider is authoritative for allocation. Our exclusion constraint
> protects the mirror. The ordering rule — never confirm without a provider
> hold — is what actually prevents a double sale.**

Each layer is necessary; none is sufficient alone.

### 8.1 The three layers

| Layer | Mechanism | Protects against | Fails when |
| --- | --- | --- | --- |
| **Display** | `availability_mirror`, TTL-bound | Showing an obviously full journey | Mirror is stale — expected, harmless |
| **Allocation** | Provider hold call (B-01) | Two passengers being sold the same seat | Provider misbehaves or is unreachable |
| **Persistence** | `seat_occupancy` GiST exclusion constraint | Our own concurrent writes corrupting the mirror | We write without a provider hold |

The layers are ordered deliberately. A display hint never confirms anything. A
provider hold is the decision. The database write records the decision and
refuses to record two conflicting ones.

### 8.2 Interleaving: two passengers, one seat

Service `S`, seat `12`, segment `[1,3)`. Two API instances, A and B, each serving
a passenger who selected the same seat.

```
time   Passenger A (instance 1)              Passenger B (instance 2)
────   ────────────────────────              ────────────────────────
t0     read mirror: seat 12 free
t1                                           read mirror: seat 12 free
t2     POST hold(seat 12, [1,3)) ──► provider
t3     provider grants hold HA
t4                                           POST hold(seat 12, [1,3)) ──► provider
t5                                           provider REFUSES (HA owns the seat)
t6     TX2a: insert occupancy HELD [1,3)     TX2b: booking FAILED + event
t7     commit → AWAITING_PAYMENT             return 409 "seats changed"
```

B never reaches the database with an occupancy row, because the provider said no
first. The exclusion constraint was not even needed — which is the normal case.

### 8.3 Interleaving: the provider double-grants

The dangerous case is a provider bug or a race inside the provider's own
allocation. Both holds are granted.

```
time   Passenger A (instance 1)              Passenger B (instance 2)
────   ────────────────────────              ────────────────────────
t2     provider grants HA
t4                                           provider grants HB   ← provider bug
t6     BEGIN; insert occupancy HELD [1,3)
t7     (row inserted, not yet committed)
t8                                           BEGIN; insert occupancy HELD [1,3)
t9                                           INSERT blocks on the GiST index
t10    COMMIT
t11                                           INSERT fails: 23P01 exclusion violation
t12                                           ROLLBACK; TX2b: FAILED + incident alert
```

PostgreSQL's exclusion constraint is enforced at index insertion, and a
conflicting insert waits for the first transaction to commit or abort. If the
first commits, the second is rejected. There is no window in which both rows
exist, and no application code is involved in the decision.

The correct response to `23P01` here is **not** a retry. It is an incident,
because it means the provider's inventory and ours disagreed. We release `HB`,
fail booking B, and alert. Silently retrying would hide a provider defect behind
a user-facing error.

### 8.4 Interleaving: both passengers pay

Suppose both holds somehow exist and both payments succeed — a scenario only
reachable if §8.3's constraint were absent.

```
A: PAID → TX6 fulfilment → occupancy CONFIRMED, ticket issued
B: PAID → TX6 fulfilment → attempt to mark occupancy CONFIRMED
                          → no occupancy row belongs to B (its insert failed)
                          → fulfilment refuses: "no live hold"
                          → booking B → REFUNDED (FR-406)
```

**A booking is only fulfilable if it owns a live occupancy row.** The check is
`SELECT ... FROM seat_occupancy WHERE booking_item_id = ... AND status IN
('HELD','CONFIRMED') FOR UPDATE`. No row means no ticket, regardless of payment
state. Money is refunded; the seat is not double-sold.

### 8.5 Interleaving: cancellation races confirmation

```
time   Cancellation (passenger)              Fulfilment (IPN worker)
────   ────────────────────────              ────────────────────────
t1     BEGIN; SELECT booking FOR UPDATE
t2     (row locked)
t3                                           BEGIN; SELECT booking FOR UPDATE → blocks
t4     status CONFIRMED → CANCELLED
t5     insert cancellation ACCEPTED
t6     COMMIT
t7                                           lock acquired; re-reads status = CANCELLED
t8                                           transition CANCELLED → CONFIRMED not allowed
t9                                           ROLLBACK; refund path taken instead
```

The `FOR UPDATE` plus re-read means the second transaction never acts on the
status it saw before blocking. The allow-list rejects the impossible transition
rather than forcing it.

### 8.6 What each layer does not protect

| Failure | Covered? | Residual risk |
| --- | --- | --- |
| Two of our requests for one seat, provider correct | Yes (provider hold) | None |
| Two of our requests, provider double-grants | Yes (exclusion) | We fail one passenger who thought they had a seat; refunded |
| Provider sells the seat to a walk-up passenger after our hold expires | No | Provider is authoritative; our mirror updates on sync |
| Provider sells the seat while our hold is live | No | Contractual issue with the provider, not a schema issue |
| We lose a hold because our process crashed | Partly | Orphan recovery (§9) re-checks or fails the booking |
| Two app instances both write occupancy without holds | Yes (exclusion) | — |
| Clock skew makes two holds look non-overlapping | No | Holds are provider-timed; we store `expires_at` as received |

The honest summary: **we can guarantee our own correctness absolutely, and the
provider's correctness only as far as the hold contract holds.** B-01 means we
cannot verify the provider's allocation beyond what it tells us. The design
makes our side impossible to double-book and makes provider divergence loud
rather than silent.

### 8.7 Why not just use a unique constraint on `(seat_id, service_id)`

Because it would forbid the segment model entirely — and because it would still
not stop a double sale if the provider allocated the same seat twice: the second
insert would fail, but only after the passenger had paid. The exclusion
constraint is strictly stronger: it allows disjoint segments (post-MVP) and
rejects overlaps at the earliest possible write, which is before payment.

### 8.8 Why not application-level "check then insert"

```
-- WRONG
SELECT count(*) FROM seat_occupancy WHERE seat_id = ... AND overlaps;
if count = 0 then INSERT;
```

Under `READ COMMITTED`, two transactions can both read zero and both insert.
The check and the insert are not atomic, and no amount of application testing
finds this until it happens in production. The exclusion constraint makes the
insert itself the check.

### 8.9 Guarantee table

| Property | Guarantee | Enforced by |
| --- | --- | --- |
| No two live occupancy rows overlap for one seat+service | Absolute | GiST exclusion constraint |
| No two `PAID` intents per booking | Absolute | Partial unique index |
| No two accepted cancellations per booking | Absolute | Partial unique index |
| No duplicate IPN application | Absolute | `provider_event_key` unique |
| No ticket without a live occupancy | Absolute | Fulfilment transaction check |
| No confirmation without payment | Absolute | State machine |
| No double sale at the provider | **Contractual, not absolute** | Provider hold (B-01) |

The last row is the one to state plainly in any status report. It is a
dependency, not a defect.

---

## 9. Background jobs

| Job | Frequency | Boundary | Locking |
| --- | --- | --- | --- |
| Hold expiry sweeper | 60 s | TX per booking | `SKIP LOCKED` |
| IPN validation retry | 30 s | TX per event | `SKIP LOCKED` |
| Outbox dispatcher | continuous | TX per message | `SKIP LOCKED` |
| Refund status poller | 5 min | TX per refund | `SKIP LOCKED` |
| Cancellation submission retry | 60 s | TX per cancellation | `SKIP LOCKED` |
| Catalogue sync | 15 min (configurable) | TX per resource | advisory lock |
| Reconciliation | daily | Read-only compare, TX per discrepancy | advisory lock |
| Retention/anonymisation | daily | TX per batch | advisory lock |
| Pending-hold orphan recovery | 5 min | TX per booking | `SKIP LOCKED` |

**Orphan recovery** exists because of the T1/T2 gap: a booking left in `DRAFT`
with no hold for longer than the provider's timeout is either completed or
failed. Without it, the gap in §4.1 decays into silent data corruption.

Each job claims work with `FOR UPDATE SKIP LOCKED`, so two instances never
process the same row and a slow row does not block the queue. This is the only
concurrency pattern used by jobs; no job processes a page of rows in one
transaction.

---

## 10. Reconciliation

Daily, and deliberately boring:

1. Fetch the gateway settlement report.
2. Compare `SUM(ledger_entry)` per day against settled amounts.
3. Any difference is a first-class record, not a log line: it is surfaced to
   Admin with booking references.
4. Corrections are compensating `ADJUSTMENT` entries, never edits.

Zero unexplained differences is NFR-403. The only way to *prove* zero is to have
a comparison that runs every day and a place for the exceptions to live.

The same pass reconciles cancellation quotes: `cancellation.fee_minor` versus the
fee actually deducted by the provider. A mismatch is a pricing defect, not a
rounding issue.

---

## 11. Schema change safety

- **Expand → migrate → contract.** Add nullable column, backfill in batches,
  switch reads, then drop. Never one release.
- Indexes are created `CONCURRENTLY`; no long exclusive locks on live tables.
- Migrations run as a gated pipeline step, not by hand (ADR-A06).
- Destructive migrations require a verified backup and a written rollback note.
- Backfills are batched and cancellable; they never run in one transaction over
  a whole table.
- Constraint additions on large tables use `NOT VALID` then `VALIDATE
  CONSTRAINT`, so the lock is short and the check is still enforced for new rows.

---

## 12. Failure modes and what the passenger sees

| Failure | Data outcome | Passenger sees |
| --- | --- | --- |
| Crash after TX1, before hold | `DRAFT`, no hold | No booking; nothing charged |
| Provider hold times out | `FAILED` | "Seats changed, try again" |
| Payment page abandoned | `AWAITING_PAYMENT` until expiry | Booking expires; no charge |
| IPN lost | `PAID` unreached; status unknown | "Payment being confirmed", then confirmed by validation retry |
| Duplicate IPN | Unchanged after first | Normal confirmation |
| Fulfilment fails after payment | `PAID` → refund `PENDING` | "We could not confirm your ticket; refunding" |
| Refund API down | Refund `PENDING`/`FAILED` | Refund status visible (FR-408) |
| Cancellation refused by provider | `cancellation(REFUSED)`, booking unchanged | "This ticket cannot be cancelled" |
| Provider unavailable | Search degrades; booking fails closed | Clear unavailability message (FR-204) |

Every row above is a state the UI must be able to render. A state the database
can reach but the UI cannot describe is a support ticket waiting to happen.

---

## 13. What must be tested before release

1. Two concurrent holds for the same seat on overlapping segments → exactly one
   succeeds.
2. Two non-overlapping segments on one seat → both succeed **only if segment
   reuse is enabled**; while NFR-401 stands unamended, the second must be
   rejected (proves the chosen rule is the one that actually runs).
3. Same `Idempotency-Key` twice → one booking, identical response.
4. IPN delivered 3× and out of order → final state identical to one delivery.
5. Amount mismatch → rejected, alert raised, no state change.
6. Crash between TX1 and TX2 → orphan recovery resolves it.
7. Concurrent cancellation → one refund, ever.
8. Refund submitted twice → one gateway refund (`provider_refund_trans_id`
   unique).
9. Cancellation accepted while confirmation is in flight → exactly one wins,
   the other is refused by the state machine.
10. Two accept-cancellation requests → one `ACCEPTED` row (partial unique).
11. Fulfilment without a live occupancy row → refused, refund path taken.
12. Simulated provider double-grant → `23P01` raised, incident logged, one
    booking failed and refunded.

These are release criteria in behaviour, not decoration. Items 1, 9 and 12 are
the ones that prove the concurrency design rather than merely exercising it.

---

## 14. Open questions raised here

| ID | Question | Blocks |
| --- | --- | --- |
| Q-DB-01 | Does the provider expose a way to list/verify its holds (needed for orphan recovery)? | Orphan recovery design |
| Q-DB-02 | What is the provider's hold timeout, and is it fixed or per-service? | `hold_expires_at` semantics (BR-002) |
| Q-DB-03 | Does the provider allow segment reuse of one seat? | A-DB-03, entire segment model |
| Q-DB-04 | Is refund settlement asynchronous, and is there a status endpoint we can poll? | T10 polling cadence |
| Q-DB-05 | Are settlement reports available as a file/API, and at what granularity? | Reconciliation (NFR-403) |
| Q-DB-06 | Does NFR-401 stay literal (one seat, one booking) or get amended to allow disjoint segments? | **Resolved 2026-12-02 — literal**; segment reuse deferred. See [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) §8.5 |
| Q-DB-07 | Expected booking volume at launch and in year one? | Partitioning thresholds |
| Q-DB-08 | Does operator reporting run on the primary or a replica? | Index load assumptions |

---

## 15. Related documents

- [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) — tables and constraints
- [`DATABASE_RELATIONSHIPS.md`](DATABASE_RELATIONSHIPS.md) — FK actions and invariants
- [`INDEXING_STRATEGY.md`](INDEXING_STRATEGY.md) — indexes used by these transactions
- [`ER_DIAGRAM.md`](ER_DIAGRAM.md) — shape of the model
- [`../05-architecture/SYSTEM_ARCHITECTURE.md`](../05-architecture/SYSTEM_ARCHITECTURE.md) §6
- [`../05-architecture/decisions/ADR-A07-sslcommerz-payment-gateway.md`](../05-architecture/decisions/ADR-A07-sslcommerz-payment-gateway.md)
