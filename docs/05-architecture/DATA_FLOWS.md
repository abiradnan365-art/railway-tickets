# Data Flows — Railway Ticket Booking System

**Status:** Approved — Stage 5, owner approval 2026-12-02
**Stage:** 5 (System Architecture)
**Date:** 2026-12-02

Sequence and state diagrams for the flows named in
[`SYSTEM_ARCHITECTURE.md`](SYSTEM_ARCHITECTURE.md) §9. Each flow states its
trigger, its transaction boundaries, and what happens when a step fails.

**Two rules apply to every flow:**

1. **No network call inside a database transaction.** Provider and gateway calls
   happen between transactions, with explicit intermediate states.
2. **External events are hints until validated.** Nothing an external system
   asserts becomes authoritative without a server-side check.

---

## 1. Journey search and availability

**Trigger:** passenger submits origin, destination and travel date.
**Requirement:** FR-201, FR-202, FR-205, NFR-201.

```mermaid
sequenceDiagram
  autonumber
  actor P as Passenger
  participant W as Web app
  participant A as API
  participant R as Redis
  participant D as Distributor adapter

  P->>W: Origin, destination, date
  W->>A: GET /journeys?from&to&date
  A->>R: Read availability snapshot
  alt Snapshot fresh
    R-->>A: Cached result with age
    A-->>W: Journeys, fares, seats, snapshot age
  else Miss or stale
    A->>D: Search journeys
    D-->>A: Journeys, fares, seat counts
    A->>R: Store snapshot (seconds, not minutes)
    A-->>W: Journeys, fares, seats
  end
  W-->>P: Results, marked stale if applicable
```

**Failure path.** If the distributor is unavailable and a snapshot exists, the
API returns it with an explicit staleness warning. If no snapshot exists, search
fails with an error and an invitation to retry — it never fabricates results.

**Invariant.** A displayed seat is a hint, not a reservation. Only the hold
(flow 2) creates a claim.

---

## 2. Booking creation and seat hold

**Trigger:** passenger selects a journey and seats.
**Requirement:** FR-301…FR-306, FR-309, NFR-401, NFR-404.
**Design:** two transactions, because a provider call must not sit inside one.

```mermaid
sequenceDiagram
  autonumber
  actor P as Passenger
  participant W as Web app
  participant A as API
  participant DB as PostgreSQL
  participant D as Distributor adapter

  P->>W: Select seats and passengers
  W->>A: POST /bookings (Idempotency-Key)
  A->>A: Validate request and idempotency key
  A->>DB: TX 1 — create booking PENDING_HOLD
  A->>D: Hold seats (no transaction open)
  alt Hold accepted
    D-->>A: Hold reference and expiry
    A->>DB: TX 2 — persist hold, AWAITING_PAYMENT
    A-->>W: Booking reference, payment next
  else Hold refused
    D-->>A: Seats unavailable or provider error
    A->>DB: TX 2 — booking FAILED, record reason
    A-->>W: Seats no longer available
  end
```

**Idempotency.** A repeated `POST` with the same `Idempotency-Key` returns the
existing booking. The key is stored with a unique constraint; the check is in
the database, not in memory.

**The window.** Between TX 1 and TX 2 a booking exists that the provider does not
know about. That window is closed by the orphan-recovery job in flow 7. It is a
deliberate cost of keeping network calls out of transactions.

**State machine**

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> PENDING_HOLD
  PENDING_HOLD --> AWAITING_PAYMENT: hold accepted
  PENDING_HOLD --> FAILED: hold refused
  AWAITING_PAYMENT --> PAID: payment validated
  AWAITING_PAYMENT --> EXPIRED: hold expires
  PAID --> CONFIRMED: provider confirms
  PAID --> REFUNDED: confirmation fails
  CONFIRMED --> COMPLETED: journey travelled
  CONFIRMED --> CANCELLED: cancellation
  CANCELLED --> REFUNDED: refund settled
  EXPIRED --> [*]
  FAILED --> [*]
  COMPLETED --> [*]
  REFUNDED --> [*]
```

Every transition writes a `booking_event` and is guarded by an optimistic
version check, so a duplicated callback cannot advance the booking twice.

---

## 3. Payment and IPN validation

**Trigger:** passenger is redirected to the gateway, pays, and the gateway calls
back.
**Requirement:** FR-401…FR-405, NFR-205, ADR-A07, CON-011.
**Critical:** the IPN is unsigned and is treated as a hint until validated.

```mermaid
sequenceDiagram
  autonumber
  actor P as Passenger
  participant W as Web app
  participant A as API
  participant DB as PostgreSQL
  participant PSP as SSLCOMMERZ
  participant K as Worker

  P->>W: Proceed to payment
  W->>A: POST /bookings/{id}/payment
  A->>DB: TX — create payment_intent
  A->>PSP: Initiate payment (tran_id, amount, currency)
  PSP-->>A: Hosted page URL
  A-->>W: Redirect target
  W-->>P: Gateway page

  P->>PSP: Pay by card, bKash, Nagad or bank
  PSP->>A: IPN (unsigned, unverified)
  A-->>PSP: 200 acknowledged immediately
  A->>PSP: Validate val_id, amount, currency
  alt Valid and matches
    PSP-->>A: Validation response
    A->>DB: TX — apply PAID once (unique event ID)
    A->>K: Enqueue fulfilment
  else Invalid or mismatched
    A->>DB: TX — record rejection, keep booking state
  end
  PSP-->>P: Redirect back
  W->>A: GET /bookings/{id}
  A-->>W: True state from database
```

**Failure paths**

| Situation | Handling |
| --- | --- |
| IPN never arrives | Worker polls the Transaction Query API; a lost callback must not lose a payment |
| Duplicate IPN | Unique provider event ID; second delivery is a no-op |
| Amount or currency mismatch | Rejected and recorded; booking does not advance |
| Payment valid but hold already expired | Booking goes to `REFUNDED` via automatic refund, never resurrected |
| Gateway unreachable | Payment step unavailable; hold expires normally |

**Egress.** Live calls originate from the registered public IP (CON-011). There
is no rotating NAT, and `store_passwd` is redacted from every URL that reaches a
log, trace or error report.

---

## 4. Fulfilment and ticket issuance

**Trigger:** payment validated (`PAID`).
**Requirement:** FR-501…FR-506, FR-406.

```mermaid
sequenceDiagram
  autonumber
  participant K as Worker
  participant DB as PostgreSQL
  participant D as Distributor adapter
  participant S as Object storage
  participant N as Notification

  K->>DB: Read PAID booking
  K->>D: Confirm booking
  alt Confirmed
    D-->>K: Ticket reference
    K->>DB: TX — CONFIRMED, booking_event, outbox event
    K->>S: Render and store PDF + QR (immutable)
    K->>DB: TX — attach ticket_document
    K->>N: Outbox delivery (flow 6)
  else Confirmation fails
    D-->>K: Error or seats lost
    K->>DB: TX — REFUNDED, refund instruction, outbox event
  end
```

**Invariant.** No ticket is issued before `CONFIRMED`. If confirmation fails
after payment, the passenger is refunded automatically (FR-406) — money is never
held without a ticket or a refund path.

**Failure path.** If object storage is unavailable, the booking stays
`CONFIRMED` and ticket rendering is retried; the passenger is not left paid but
unbooked.

---

## 5. Cancellation and refund

**Trigger:** passenger requests cancellation, or an operator initiates one.
**Requirement:** FR-407…FR-410, FR-406, Q-08.
**Note:** eligibility is provider policy, not ours.

```mermaid
sequenceDiagram
  autonumber
  actor P as Passenger
  participant A as API
  participant DB as PostgreSQL
  participant D as Distributor adapter
  participant PSP as SSLCOMMERZ

  P->>A: Request cancellation
  A->>D: Fetch cancellation eligibility
  D-->>A: Eligible, fee, refundable amount
  A->>DB: TX — record cancellation intent
  A->>D: Cancel with provider
  alt Cancellation accepted
    D-->>A: Cancellation reference
    A->>DB: TX — CANCELLED, ledger compensating entry
    A->>PSP: Refund (bank_tran_id, amount)
    PSP-->>A: Refund accepted (async settlement)
    A->>DB: TX — refund record, REFUNDED when settled
  else Refused
    D-->>A: Reason
    A->>DB: TX — record refusal, booking unchanged
  end
```

**Idempotency.** A repeated cancellation request returns the existing
cancellation and refund; it never creates a second refund. The unique
`provider_refund_trans_id` enforces this at the database, and FR-407 (amended
2026-12-02) requires it.

**Ledger rule.** A refund is a new compensating entry, never an edit of the
original payment entry. Balances are derived, not overwritten.

**Settlement.** The gateway settles asynchronously. The passenger sees a pending
refund until reconciliation confirms settlement (flow 7); the UI must not claim
money has arrived before it has.

---

## 6. Notification delivery

**Trigger:** any domain event requiring a message — OTP, booking confirmation,
ticket link, cancellation, refund.
**Requirement:** FR-601…FR-604.

```mermaid
sequenceDiagram
  autonumber
  participant Domain as Booking / Payment
  participant DB as PostgreSQL
  participant K as Worker
  participant SMS as SMS provider
  participant Mail as Email provider

  Domain->>DB: TX — write domain change and outbox row together
  K->>DB: Claim due outbox rows (SKIP LOCKED)
  alt Channel is SMS
    K->>SMS: Send message
    SMS-->>K: Accepted or failed
  else Channel is email
    K->>Mail: Send message
    Mail-->>K: Accepted or failed
  end
  K->>DB: Record delivery_attempt, mark sent or schedule retry
```

**Invariant.** The outbox row is written in the same transaction as the domain
change. A confirmed booking always has a queued notification; a failed
notification never rolls back a booking.

**Delivery semantics.** At-least-once. A deduplication key (event type plus
aggregate ID) prevents the common duplicate; the message itself states the
booking reference so a rare duplicate is harmless rather than confusing.

**Failure path.** Bounded retries with backoff, then a permanent-failure record
visible to operators. Retrying forever hides outages instead of surfacing them.

---

## 7. Reconciliation and orphan recovery

**Trigger:** schedule — frequent for orphans, daily for settlement.
**Requirement:** FR-314, NFR-402, NFR-403, FR-410; settlement granularity is
Q-DB-05.

```mermaid
sequenceDiagram
  autonumber
  participant K as Worker
  participant DB as PostgreSQL
  participant D as Distributor adapter
  participant PSP as SSLCOMMERZ
  participant N as Notification

  Note over K,DB: Orphan recovery — every few minutes
  K->>DB: Find bookings in PENDING_HOLD past threshold
  K->>D: Query whether a hold exists
  alt Hold exists
    D-->>K: Hold reference
    K->>DB: Reconcile to AWAITING_PAYMENT
  else No hold
    D-->>K: Not found
    K->>DB: Mark FAILED, record resolution
  end

  Note over K,PSP: Settlement reconciliation — daily
  K->>PSP: Fetch settlement report
  PSP-->>K: Settled transactions
  K->>DB: Compare with payment_intent and ledger_entry
  alt Discrepancy found
    K->>DB: Record discrepancy, raise operator task
    K->>N: Notify operator
  else Matched
    K->>DB: Mark reconciled
  end
```

**Why this exists.** The two-transaction booking flow (flow 2) and the
asynchronous gateway both create windows where our record and the external
world can disagree. Reconciliation is how the system converges without a human
noticing. Without it, every requirement could still pass while bookings silently
accumulate that the provider has never heard of — which is why FR-314 requires
it (amendment A5, 2026-12-02).

**Settlement granularity** is unconfirmed (Q-DB-05). If the gateway provides only
aggregate totals, reconciliation degrades to totals plus spot checks, and that
limitation must be stated rather than hidden.

---

## 8. Administrative and audit actions

**Trigger:** operator or admin action — role change, configuration change,
manual cancellation, support lookup.
**Requirement:** FR-801…FR-807, FR-906.

```mermaid
sequenceDiagram
  autonumber
  actor S as Operator / Admin
  participant W as Web app
  participant A as API
  participant DB as PostgreSQL

  S->>W: Perform privileged action
  W->>A: Request with session cookie
  A->>A: Check role and scope at the API
  alt Authorised
    A->>DB: TX — apply change
    A->>DB: TX — append audit_entry (actor, role, before/after, correlation)
    A-->>W: Result
  else Not authorised
    A->>DB: Append denied attempt to audit
    A-->>W: 403
  end
```

**Rules**

- Authorisation is checked at the API. The UI hiding a button is not a control.
- The audit entry is written in the same transaction as the change, so an action
  cannot succeed without being audited.
- The audit log is append-only. There is no update or delete path, including for
  administrators.
- Denied attempts are recorded too; the absence of a denial is itself evidence.

---

## 9. Privacy export and deletion

**Trigger:** data-subject request, or the retention schedule.
**Requirement:** FR-901…FR-906, NFR-601…NFR-608.

```mermaid
sequenceDiagram
  autonumber
  actor P as Passenger
  participant A as API
  participant K as Worker
  participant DB as PostgreSQL
  participant S as Object storage

  P->>A: Request export or deletion
  A->>A: Verify identity and authority
  A->>DB: Record request with timestamp and scope
  A->>K: Enqueue job
  alt Export
    K->>DB: Collect profile, bookings, consent, tickets
    K->>S: Collect ticket artefacts
    K-->>P: Machine-readable package via secure link
  else Deletion
    K->>DB: Delete or anonymise in-scope records
    K->>S: Delete ticket artefacts
    K->>DB: Record what was retained and why
    K-->>P: Confirmation with retention disclosure
  end
```

**Retention exception.** Financial records, audit entries and tickets required
for dispute resolution are retained under the retention schedule even when other
personal data is deleted. The passenger is told this explicitly — a deletion
that silently keeps the invoice is worse than one that explains why.

**Invariant.** Every export and deletion is itself audited. Deletion is a
recorded event, not an absence of data.

---

## 10. Flow-to-component matrix

| Flow | API | Worker | PostgreSQL | Redis | Provider | PSP | Storage |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 Search | ✓ | | ✓ | ✓ | ✓ | | |
| 2 Booking | ✓ | | ✓ | ✓ | ✓ | | |
| 3 Payment | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| 4 Fulfilment | | ✓ | ✓ | | ✓ | | ✓ |
| 5 Cancellation | ✓ | ✓ | ✓ | | ✓ | ✓ | |
| 6 Notifications | | ✓ | ✓ | | | | |
| 7 Reconciliation | | ✓ | ✓ | | ✓ | ✓ | |
| 8 Admin / audit | ✓ | | ✓ | ✓ | | | |
| 9 Privacy | ✓ | ✓ | ✓ | | | | ✓ |
