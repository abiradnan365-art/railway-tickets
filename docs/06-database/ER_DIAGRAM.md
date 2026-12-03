# ER Diagram — Railway Ticket Booking System

**Status:** Approved — 2026-12-02
**Stage:** 6 (Database Engineering)
**Date:** 2026-12-02

Companion to [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md), which holds the full
attribute definitions. These diagrams show shape and cardinality; they are not
DDL and no tables are created in this stage.

---

## 1. Overview

Five clusters, drawn separately because one diagram would be unreadable:

| Cluster | Authority | Editable by us? |
| --- | --- | --- |
| Catalogue (route, schedule, service, coach, seat, fare) | Provider | Mirrored only |
| Inventory (occupancy, mirror) | Provider | Our holds only |
| Commerce (account, booking, hold, cancellation) | Us | Yes |
| Money (intent, event, refund, ledger) | Us, reconciled to provider | Append-only |
| Fulfilment and platform (ticket, outbox, audit) | Us | Append-only where marked |

---

## 2. Catalogue and route model

```mermaid
erDiagram
    STATION ||--o{ ROUTE_STATION : appears at
    ROUTE ||--o{ ROUTE_STATION : ordered by sequence_no
    ROUTE ||--o{ SCHEDULE : operated as
    TRAIN ||--o{ SCHEDULE : runs as
    SCHEDULE ||--o{ SERVICE : instantiated on a date
    ROUTE ||--o{ FARE : priced along
    TRAVEL_CLASS ||--o{ FARE : priced per class
    TRAVEL_CLASS ||--o{ COACH : configures
    SERVICE ||--o{ COACH : carries
    COACH ||--o{ SEAT : contains

    STATION {
        uuid station_id PK
        text code UK
        text name_en
        boolean is_active
    }
    ROUTE {
        uuid route_id PK
        text code UK
        text name
        boolean is_active
    }
    ROUTE_STATION {
        uuid route_station_id PK
        uuid route_id FK
        uuid station_id FK
        smallint sequence_no
        integer arrival_offset_min
        integer departure_offset_min
        numeric distance_km
    }
    TRAIN {
        uuid train_id PK
        text train_number UK
        text name
    }
    SCHEDULE {
        uuid schedule_id PK
        uuid train_id FK
        uuid route_id FK
        time departure_local_time
        smallint runs_on
        date valid_from
        date valid_to
    }
    SERVICE {
        uuid service_id PK
        uuid schedule_id FK
        date service_date
        text status
        text provider_service_ref
    }
    TRAVEL_CLASS {
        uuid travel_class_id PK
        text code UK
        text name
        smallint display_rank
    }
    COACH {
        uuid coach_id PK
        uuid service_id FK
        text coach_number
        uuid travel_class_id FK
        smallint seat_count
    }
    SEAT {
        uuid seat_id PK
        uuid coach_id FK
        text seat_number
        text seat_type
    }
    FARE {
        uuid fare_id PK
        uuid route_id FK
        uuid from_station_id FK
        uuid to_station_id FK
        uuid travel_class_id FK
        bigint amount_minor
        date valid_from
    }
```

**Reading the model.** `ROUTE_STATION.sequence_no` is the load-bearing column.
A journey is not "Dhaka to Chattogram"; it is the interval
`[1, 3)` on one `SERVICE`. Every segment boundary in the system — occupancy,
fares, availability — is arithmetic on that small integer.

`SERVICE` exists because a `SCHEDULE` has no seats. Seats belong to a dated run.

---

## 3. Inventory and overlapping reservations

```mermaid
erDiagram
    SERVICE ||--o{ SEAT_OCCUPANCY : allocates
    SEAT ||--o{ SEAT_OCCUPANCY : occupied on
    BOOKING_ITEM ||--o| SEAT_OCCUPANCY : claims
    SERVICE ||--o{ CLASS_POOL_OCCUPANCY : pooled by class
    TRAVEL_CLASS ||--o{ CLASS_POOL_OCCUPANCY : quantified by

    SEAT_OCCUPANCY {
        uuid occupancy_id PK
        uuid service_id FK
        uuid seat_id FK
        smallint from_seq
        smallint to_seq
        text status
        uuid booking_item_id FK
        timestamptz expires_at
    }
    CLASS_POOL_OCCUPANCY {
        uuid pool_id PK
        uuid service_id FK
        uuid travel_class_id FK
        smallint from_seq
        smallint to_seq
        smallint capacity
        smallint held_count
        smallint confirmed_count
    }
```

The exclusion constraint lives on `SEAT_OCCUPANCY` and is not expressible in
Mermaid, so it is stated here instead:

```
(seat_id, service_id, int4range(from_seq, to_seq)) EXCLUDE OVERLAPPING
WHERE status IN ('HELD','CONFIRMED')
```

Two rows for the same seat and service may coexist **only** if their segment
ranges are disjoint and both are live. That single constraint is the difference
between a booking system and a seat lottery.

The constraint *permits* disjoint segments. The MVP deliberately does not use
that freedom — occupancy is written as the whole journey until NFR-401 is
amended (`DATABASE_SCHEMA.md` §8.5).

```mermaid
flowchart LR
    subgraph R["Route: Dhaka(1) → Comilla(2) → Chattogram(3)"]
        direction LR
        S1["1 Dhaka"] --- S2["2 Comilla"] --- S3["3 Chattogram"]
    end
    subgraph A["Passenger A: [1,3)"]
        A1["Occupies seat for the whole run"]
    end
    subgraph B["Passenger B: [1,2)"]
        B1["Occupies Dhaka→Comilla"]
    end
    subgraph C["Passenger C: [2,3)"]
        C1["Occupies Comilla→Chattogram"]
    end
    A -.->|"blocks everything"| R
    B -.->|"no conflict with C"| R
    C -.->|"no conflict with B"| R
```

B and C may share one physical seat on one service. A may not share it with
either. This is the entire business case for the segment model.

---

## 4. Commerce: accounts and bookings

```mermaid
erDiagram
    ACCOUNT ||--o| PASSENGER_PROFILE : has
    ACCOUNT ||--o{ CREDENTIAL : authenticates with
    ACCOUNT ||--o{ SESSION : opens
    ACCOUNT ||--o{ CONSENT : records
    ACCOUNT ||--o{ BOOKING : places
    SERVICE ||--o{ BOOKING : is booked as
    TRAVEL_CLASS ||--o{ BOOKING : sold in
    BOOKING ||--o{ BOOKING_ITEM : contains one per passenger
    BOOKING ||--o{ BOOKING_EVENT : transitions through
    BOOKING ||--o| HOLD : holds inventory with
    BOOKING ||--o{ CANCELLATION : may be cancelled by
    ACCOUNT ||--o{ CANCELLATION : requests

    ACCOUNT {
        uuid account_id PK
        text mobile UK
        text email UK
        text status
        text role
        timestamptz verified_at
    }
    PASSENGER_PROFILE {
        uuid profile_id PK
        uuid account_id FK
        text full_name
        text mobile
        text email
    }
    CREDENTIAL {
        uuid credential_id PK
        uuid account_id FK
        text type
        text secret_hash
    }
    SESSION {
        uuid session_id PK
        uuid account_id FK
        text token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
    }
    CONSENT {
        uuid consent_id PK
        uuid account_id FK
        text purpose
        text policy_version
        boolean granted
    }
    BOOKING {
        uuid booking_id PK
        text reference UK
        uuid account_id FK
        uuid service_id FK
        text status
        bigint total_minor
        jsonb fare_snapshot
        timestamptz hold_expires_at
        integer version
    }
    BOOKING_ITEM {
        uuid booking_item_id PK
        uuid booking_id FK
        text passenger_name
        uuid seat_id FK
        smallint from_seq
        smallint to_seq
        bigint fare_minor
        text status
    }
    BOOKING_EVENT {
        bigint event_id PK
        uuid booking_id FK
        text from_status
        text to_status
        text cause
    }
    HOLD {
        uuid hold_id PK
        uuid booking_id FK
        text provider_hold_ref
        timestamptz expires_at
        text status
    }
    CANCELLATION {
        uuid cancellation_id PK
        uuid booking_id FK
        uuid requested_by FK
        text actor_role
        text reason
        text status
        bigint fee_minor
        bigint refundable_minor
        text policy_ref
        timestamptz quoted_at
        timestamptz decided_at
    }
```

`BOOKING.version` is the optimistic lock. `BOOKING_EVENT` is the audit trail of
how the row reached its current state — the row alone cannot explain itself.

`HOLD` is one-to-optional because a booking may fail before the provider ever
grants a hold. It is not a child of `BOOKING_ITEM`: holds are per booking in the
provider's model, and pretending otherwise would create a false precision.

---

## 5. Money and fulfilment

```mermaid
erDiagram
    BOOKING ||--o{ PAYMENT_INTENT : is paid by
    PAYMENT_INTENT ||--o{ PAYMENT_EVENT : receives
    PAYMENT_INTENT ||--o{ REFUND : is refunded by
    CANCELLATION ||--o{ REFUND : causes
    BOOKING ||--o{ LEDGER_ENTRY : records
    BOOKING_ITEM ||--o| TICKET : is issued as
    TICKET ||--o{ TICKET_DOCUMENT : rendered to

    PAYMENT_INTENT {
        uuid payment_intent_id PK
        uuid booking_id FK
        text gateway
        text provider_tran_id UK
        bigint amount_minor
        text status
        timestamptz paid_at
    }
    PAYMENT_EVENT {
        bigint payment_event_id PK
        uuid payment_intent_id FK
        text provider_event_key UK
        text event_type
        text outcome
        bigint amount_minor
        jsonb payload_redacted
    }
    REFUND {
        uuid refund_id PK
        uuid payment_intent_id FK
        uuid booking_id FK
        uuid cancellation_id FK
        bigint amount_minor
        text reason
        text status
        text provider_refund_trans_id UK
        text provider_bank_tran_id
    }
    LEDGER_ENTRY {
        bigint entry_id PK
        uuid booking_id FK
        text entry_type
        bigint amount_minor
        text reference_type
        uuid reference_id
        timestamptz occurred_at
    }
    TICKET {
        uuid ticket_id PK
        uuid booking_id FK
        uuid booking_item_id FK
        text ticket_number UK
        text status
        timestamptz issued_at
    }
    TICKET_DOCUMENT {
        uuid document_id PK
        uuid ticket_id FK
        text storage_key
        text checksum
        uuid superseded_by FK
    }
```

`PAYMENT_EVENT.provider_event_key` is unique, so a replayed IPN inserts nothing.
`LEDGER_ENTRY` has no update path: money that moved stays moved, and a
correction is a new row with an opposing amount.

`REFUND.provider_bank_tran_id` is the gateway's refund key. It is captured at
validation time because the refund API cannot be called without it.

---

## 6. Platform

```mermaid
erDiagram
    OUTBOX ||--o{ DELIVERY_ATTEMPT : retried as
    BOOKING ||--o{ OUTBOX : enqueues

    OUTBOX {
        uuid outbox_id PK
        text topic
        text aggregate_type
        uuid aggregate_id
        jsonb payload
        text status
        smallint attempts
        timestamptz next_attempt_at
        text dedupe_key UK
    }
    DELIVERY_ATTEMPT {
        uuid attempt_id PK
        uuid outbox_id FK
        text channel
        text provider_ref
        text status
        text error_code
    }
    AUDIT_ENTRY {
        bigint entry_id PK
        text actor_type
        uuid actor_id
        text action
        text target_type
        uuid target_id
        jsonb before
        jsonb after
        text correlation_id
    }
    IDEMPOTENCY_KEY {
        text key PK
        text scope
        text request_hash
        jsonb response_snapshot
        timestamptz expires_at
    }
    CONFIGURATION {
        text key PK
        jsonb value
        uuid updated_by
    }
    PROVIDER_SYNC_STATE {
        text resource PK
        timestamptz last_synced_at
        text cursor
        text status
    }
```

`IDEMPOTENCY_KEY` and `AUDIT_ENTRY` have no foreign keys by design: they must
survive deletion of the rows they refer to, because the record of an action is
more durable than the thing acted on.

---

## 7. Relationship rules

| Relationship | Cardinality | Enforced by |
| --- | --- | --- |
| Route → route_station | 1 : N, ordered | `UNIQUE (route_id, sequence_no)` |
| Schedule → service | 1 : N | `UNIQUE (schedule_id, service_date)` |
| Service → coach → seat | 1 : N : N | Composite uniques per parent |
| Seat × service × segment | 0..N **disjoint** | Exclusion constraint |
| Booking → booking_item | 1 : N (≥ 1) | Application invariant |
| Booking → hold | 1 : 0..1 live | Partial unique index on `status = 'ACTIVE'` |
| Booking → payment_intent | 1 : N, one `PAID` | Partial unique index |
| Payment_intent → refund | 1 : N, one per reason | Unique partial index |
| Booking → cancellation | 1 : 0..N, one accepted | Partial unique index on `ACCEPTED`/`COMPLETED` |
| Cancellation → refund | 1 : 0..N | `refund.cancellation_id` |
| Booking_item → ticket | 1 : 0..1 | `UNIQUE (booking_item_id)` |
| Ticket → ticket_document | 1 : N, chained | `superseded_by` self-reference |

Composite uniques per parent means: `UNIQUE (service_id, coach_number)` and
`UNIQUE (coach_id, seat_number)` — stated in full in `DATABASE_SCHEMA.md` §4.5.

---

## 8. What the diagrams deliberately omit

- Column-level `PRIMARY KEY` / `FOREIGN KEY` markers on every row: shown once,
  not repeated per diagram, to keep the shapes readable.
- Partial indexes and check constraints: these belong in
  [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) §9.
- Tenant or shard keys: there is one operator and one market (D-01), so there
  is no multi-tenancy dimension. Adding one later is a schema change, and that
  is the correct time to pay for it.
