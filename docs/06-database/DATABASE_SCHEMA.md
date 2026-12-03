# Database Schema — Railway Ticket Booking System

**Status:** Approved — 2026-12-02
**Stage:** 6 (Database Engineering)
**Date:** 2026-12-02
**Engine:** PostgreSQL (ADR-A02)
**Scope:** Logical and physical design only. **No DDL, tables, indexes or
migrations are created in this stage.**

---

## 1. Scope and basis

### 1.1 In scope

- Entities, attributes, data types, keys and constraints.
- Normalisation decisions and their justification.
- The route / segment / seat model and overlapping reservations.
- Constraint enforcement, including what the database guarantees and what it
  cannot.
- Retention rules.

Transaction boundaries and concurrency are in
[`TRANSACTION_DESIGN.md`](TRANSACTION_DESIGN.md). Cardinality and referential
integrity are in [`DATABASE_RELATIONSHIPS.md`](DATABASE_RELATIONSHIPS.md).
Indexes are in [`INDEXING_STRATEGY.md`](INDEXING_STRATEGY.md).

### 1.2 Out of scope

- SQL DDL, migrations, seed data, ORM models.
- Physical sizing, hardware provisioning, backup tooling.
- Analytics/warehouse schemas.
- Search index design beyond what PostgreSQL provides.

### 1.3 Inputs

| Input | Used for |
| --- | --- |
| `02-requirements/REQUIREMENTS.md` | FR-301…FR-410, NFR-401…NFR-405, NFR-601…NFR-608 |
| `05-architecture/SYSTEM_ARCHITECTURE.md` §6 | Entity names and module ownership already committed |
| `05-architecture/decisions/ADR-A02` | PostgreSQL as sole system of record |
| `05-architecture/decisions/ADR-A07` | Payment identifiers (`tran_id`, `val_id`, `bank_tran_id`) |
| `02-requirements/HOSTING_AND_RESIDENCY.md` | Residency and retention constraints |

### 1.4 Blockers affecting the design

| ID | Effect on this design |
| --- | --- |
| **B-01** | The distributor, not our database, is authoritative for seat allocation. Our inventory tables are a **mirror plus our own holds**, never the source of truth. |
| **Q-20** | If the provider exposes only class-level availability, physical-seat occupancy is impossible. The design supports two inventory modes (§8). |
| **Q-10** | Passenger identity fields are undetermined; the schema stores only what is needed and marks optional fields. |
| **Q-14** | Operator scope undetermined; the audit model is designed to be role-agnostic. |
| **Q-15 / Q-15a** | Retention periods for logs and backups are unconfirmed; proposed values are marked. |

## 2. Conventions

| Concern | Rule |
| --- | --- |
| Naming | `snake_case`; tables singular; join tables named for the relationship |
| Primary keys | `uuid` generated application-side (v7-style, time-ordered) for write-heavy tables; `bigint identity` for append-only high-volume tables (`ledger_entry`, `booking_event`, `payment_event`, `audit_entry`) |
| Money | `bigint` **minor units** in BDT (poisha). Never `float`/`double` (NFR-405). Column names end `_minor` |
| Currency | `char(3)` with `CHECK (currency = 'BDT')` while CON-002 holds |
| Time | `timestamptz` in UTC; `date` for service dates; display in `Asia/Dhaka` (NFR-707) |
| Enumerations | `text` + `CHECK` constraint, never magic integers. Native enums are avoided because adding a value to an enum is a migration, while widening a check is a normal change |
| Booleans | `boolean NOT NULL DEFAULT false` |
| Soft delete | **Not used** for financial records. `deleted_at` only on `account` and `passenger_profile`, where no retention obligation applies |
| Immutability | `ledger_entry`, `booking_event`, `audit_entry`, `payment_event` are append-only; enforced by revoked `UPDATE`/`DELETE` grants and a guard trigger |
| PII | Columns carrying personal data are tagged in the data dictionary (`pii: true`) so residency, export and retention jobs target them mechanically |
| JSON | `jsonb` only for payloads we do not query by field (provider payloads, audit diffs, fare snapshots). Anything filtered or joined is a column |
| Nullability | `NOT NULL` unless absence is meaningful. A nullable column needs a documented reason, not a default |

## 3. Table inventory

**35 tables** across six domain groups. Each table has exactly one owning
module; cross-module joins are a boundary violation (SYSTEM_ARCHITECTURE §6).

| Group | Tables | Count | Owner module |
| --- | --- | --- | --- |
| Reference / catalogue | `station`, `train`, `route`, `route_station`, `schedule`, `service`, `travel_class`, `coach`, `seat`, `fare` | 10 | Catalogue |
| Inventory | `seat_occupancy`, `class_pool_occupancy`, `availability_mirror` | 3 | Inventory |
| Commerce | `account`, `credential`, `session`, `passenger_profile`, `consent`, `booking`, `booking_item`, `booking_event`, `hold`, `cancellation` | 10 | Booking / Identity |
| Money | `payment_intent`, `payment_event`, `refund`, `ledger_entry` | 4 | Payment |
| Fulfilment | `ticket`, `ticket_document` | 2 | Ticketing |
| Platform | `outbox`, `delivery_attempt`, `idempotency_key`, `audit_entry`, `configuration`, `provider_sync_state` | 6 | Platform |

The catalogue groups are a **mirror** of provider data. A record here is never
evidence that the provider will sell that seat.

## 4. Reference and catalogue

### 4.1 `station`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `station_id` | uuid | PK | |
| `code` | text | UNIQUE, NOT NULL | Provider-issued station code |
| `name_en` | text | NOT NULL | |
| `name_bn` | text | NULL | Reserved for localisation, not displayed in MVP |
| `latitude` / `longitude` | numeric(9,6) | NULL | Optional; not required for booking |
| `is_active` | boolean | NOT NULL DEFAULT true | |

### 4.2 `train`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `train_id` | uuid | PK | |
| `train_number` | text | UNIQUE, NOT NULL | Provider identifier |
| `name` | text | NOT NULL | |
| `is_active` | boolean | NOT NULL DEFAULT true | |

### 4.3 `route` and `route_station`

A **route** is an ordered list of stations. A **journey segment** is the
half-open interval between two positions on that list.

| `route` | Type | Constraints |
| --- | --- | --- |
| `route_id` | uuid | PK |
| `code` | text | UNIQUE, NOT NULL |
| `name` | text | NOT NULL |
| `is_active` | boolean | NOT NULL DEFAULT true |

| `route_station` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `route_station_id` | uuid | PK | |
| `route_id` | uuid | FK → `route`, NOT NULL | |
| `station_id` | uuid | FK → `station`, NOT NULL | |
| `sequence_no` | smallint | NOT NULL, `CHECK (> 0)` | Ordering; **defines segment arithmetic** |
| `arrival_offset_min` | integer | NULL, `CHECK (>= 0)` | Minutes from origin departure |
| `departure_offset_min` | integer | NULL, `CHECK (>= 0)` | Minutes from origin departure |
| `distance_km` | numeric(7,2) | NULL, `CHECK (>= 0)` | |

Constraints: `UNIQUE (route_id, sequence_no)`,
`UNIQUE (route_id, station_id)`.

The second unique constraint assumes a route never calls the same station
twice. A real service that does needs a different rule — **assumption A-DB-01**.

### 4.4 `schedule` and `service`

The template/instance split is deliberate: schedules repeat, services are dated.

| `schedule` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `schedule_id` | uuid | PK | |
| `train_id` | uuid | FK → `train`, NOT NULL | |
| `route_id` | uuid | FK → `route`, NOT NULL | |
| `departure_local_time` | time | NOT NULL | Local clock time at origin |
| `runs_on` | smallint | NOT NULL, `CHECK (BETWEEN 1 AND 127)` | Bitmask, Monday = bit 0 |
| `valid_from` / `valid_to` | date | NOT NULL, `CHECK (valid_to >= valid_from)` | |
| `provider_schedule_ref` | text | UNIQUE, NULL | Provider's identifier |

| `service` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `service_id` | uuid | PK | |
| `schedule_id` | uuid | FK → `schedule`, NOT NULL | |
| `service_date` | date | NOT NULL | Origin departure date, local |
| `status` | text | NOT NULL, `CHECK IN ('SCHEDULED','CANCELLED','COMPLETED')` | |
| `provider_service_ref` | text | NULL | |

Constraints: `UNIQUE (schedule_id, service_date)`.

A service is the unit every inventory row hangs from — never a schedule, because
"seat 12 on the 07:00 train" is meaningless without a date.

### 4.5 `travel_class`, `coach`, `seat`

| `travel_class` | Type | Constraints |
| --- | --- | --- |
| `travel_class_id` | uuid | PK |
| `code` | text | UNIQUE, NOT NULL (provider code) |
| `name` | text | NOT NULL |
| `display_rank` | smallint | NOT NULL, `CHECK (> 0)` |

| `coach` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `coach_id` | uuid | PK | Per **service**, not per train |
| `service_id` | uuid | FK → `service`, NOT NULL | |
| `coach_number` | text | NOT NULL | Provider layout |
| `travel_class_id` | uuid | FK → `travel_class`, NOT NULL | |
| `seat_count` | smallint | NOT NULL, `CHECK (> 0)` | Denormalised for capacity queries |

`UNIQUE (service_id, coach_number)`.

| `seat` | Type | Constraints |
| --- | --- | --- |
| `seat_id` | uuid | PK |
| `coach_id` | uuid | FK → `coach`, NOT NULL |
| `seat_number` | text | NOT NULL |
| `seat_type` | text | NULL (window/aisle, provider-defined) |

`UNIQUE (coach_id, seat_number)`.

### 4.6 `fare`

| Column | Type | Constraints |
| --- | --- | --- |
| `fare_id` | uuid | PK |
| `route_id` | uuid | FK → `route`, NOT NULL |
| `from_station_id` | uuid | FK → `station`, NOT NULL |
| `to_station_id` | uuid | FK → `station`, NOT NULL |
| `travel_class_id` | uuid | FK → `travel_class`, NOT NULL |
| `amount_minor` | bigint | NOT NULL, `CHECK (>= 0)` |
| `currency` | char(3) | NOT NULL, `CHECK (= 'BDT')` |
| `valid_from` / `valid_to` | date | NOT NULL, `CHECK (valid_to >= valid_from)` |

`UNIQUE (route_id, from_station_id, to_station_id, travel_class_id, valid_from)`.

Fares are **never computed by us from distance** — they are provider data (we
display, we do not invent). A new fare version is a new row, never an update, so
historical bookings remain explicable. **Assumption A-DB-04.**

## 5. Commerce

### 5.1 `account`, `credential`, `session`

| `account` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `account_id` | uuid | PK | |
| `mobile` | text | UNIQUE, NULL | E.164; one of mobile/email required |
| `email` | text | UNIQUE, NULL | Lower-cased |
| `status` | text | NOT NULL, `CHECK IN ('UNVERIFIED','VERIFIED','LOCKED','DISABLED')` | |
| `role` | text | NOT NULL, `CHECK IN ('PASSENGER','OPERATOR','ADMIN')` | D-06 |
| `verified_at` | timestamptz | NULL | |
| `failed_login_count` | smallint | NOT NULL DEFAULT 0, `CHECK (>= 0)` | |
| `locked_until` | timestamptz | NULL | |
| `created_at` | timestamptz | NOT NULL DEFAULT now() | |
| `deleted_at` | timestamptz | NULL | Anonymisation marker |

`CHECK (mobile IS NOT NULL OR email IS NOT NULL)`.

One role per account keeps authorisation simple; multi-role staff are separate
accounts. This is a deliberate trade-off, not an oversight.

| `credential` | Type | Constraints |
| --- | --- | --- |
| `credential_id` | uuid | PK |
| `account_id` | uuid | FK → `account`, NOT NULL |
| `type` | text | NOT NULL, `CHECK IN ('PASSWORD','TOTP')` |
| `secret_hash` | text | NOT NULL (Argon2id; TOTP seed encrypted) |
| `created_at` | timestamptz | NOT NULL |
| `rotated_at` | timestamptz | NULL |

`UNIQUE (account_id, type)`.

| `session` | Type | Constraints |
| --- | --- | --- |
| `session_id` | uuid | PK |
| `account_id` | uuid | FK → `account`, NOT NULL |
| `token_hash` | text | UNIQUE, NOT NULL |
| `created_at` / `expires_at` | timestamptz | NOT NULL, `CHECK (expires_at > created_at)` |
| `revoked_at` | timestamptz | NULL |
| `ip_hash` / `user_agent_hash` | text | NULL — hashed, not raw |

### 5.2 `passenger_profile` and `consent`

| `passenger_profile` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `profile_id` | uuid | PK | |
| `account_id` | uuid | FK → `account`, UNIQUE, NOT NULL | One profile per account |
| `full_name` | text | NOT NULL | PII |
| `mobile` | text | NULL | PII |
| `email` | text | NULL | PII |
| `date_of_birth` | date | NULL | **Only if** the provider requires it (Q-10) |

| `consent` | Type | Constraints |
| --- | --- | --- |
| `consent_id` | uuid | PK |
| `account_id` | uuid | FK → `account`, NOT NULL |
| `purpose` | text | NOT NULL |
| `policy_version` | text | NOT NULL |
| `granted` | boolean | NOT NULL |
| `recorded_at` | timestamptz | NOT NULL |
| `withdrawn_at` | timestamptz | NULL |

Append-only: a withdrawal is a new row, not an update. That is what makes
"versioned consent" (FR-901) provable rather than asserted.

### 5.3 `booking`, `booking_item`, `booking_event`, `hold`

| `booking` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `booking_id` | uuid | PK | |
| `reference` | text | UNIQUE, NOT NULL | Passenger-facing, e.g. 8 chars |
| `account_id` | uuid | FK → `account`, NOT NULL | |
| `service_id` | uuid | FK → `service`, NOT NULL | |
| `travel_class_id` | uuid | FK → `travel_class`, NOT NULL | |
| `status` | text | NOT NULL, `CHECK IN (...)` | See state machine, TRANSACTION_DESIGN §3 |
| `currency` | char(3) | NOT NULL, `CHECK (= 'BDT')` | |
| `total_minor` | bigint | NOT NULL, `CHECK (>= 0)` | Snapshot of the total charged |
| `fare_snapshot` | jsonb | NOT NULL | Train name, times, per-item fares **as sold** |
| `hold_expires_at` | timestamptz | NULL | |
| `version` | integer | NOT NULL DEFAULT 0 | Optimistic concurrency |
| `created_at` / `updated_at` | timestamptz | NOT NULL | |

`fare_snapshot` is a deliberate denormalisation: a later fare change or
timetable edit must never rewrite a completed sale. This is the difference
between an auditable booking and a mutable one.

| `booking_item` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `booking_item_id` | uuid | PK | One row per passenger |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `passenger_name` | text | NOT NULL | PII |
| `passenger_age` | smallint | NULL, `CHECK (BETWEEN 0 AND 120)` | PII, only if required |
| `passenger_type` | text | NULL | Provider-defined category |
| `seat_id` | uuid | FK → `seat`, NULL | NULL when inventory is pool-mode |
| `from_seq` / `to_seq` | smallint | NOT NULL | Segment on the service's route |
| `fare_minor` | bigint | NOT NULL, `CHECK (>= 0)` | |
| `status` | text | NOT NULL, `CHECK IN ('ACTIVE','CANCELLED')` | |

`CHECK (from_seq < to_seq)`.

The segment must also lie inside the route's sequence range. That cannot be a
plain `CHECK` because it depends on another table; it is enforced by a trigger
or by the application inside the transaction that creates the item. Recorded as
a non-FK invariant in `DATABASE_RELATIONSHIPS.md` §6.

| `booking_event` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `event_id` | bigint | PK, identity | |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `from_status` / `to_status` | text | NOT NULL | |
| `cause` | text | NOT NULL, `CHECK IN ('USER','PAYMENT','EXPIRY','OPERATOR','SYSTEM')` | |
| `actor_id` | uuid | NULL | No FK: must survive account deletion |
| `occurred_at` | timestamptz | NOT NULL | |

Append-only, partitioned later by month if volume warrants it.

| `hold` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `hold_id` | uuid | PK | |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `provider_hold_ref` | text | NOT NULL | Provider's reservation id |
| `expires_at` | timestamptz | NOT NULL | Provider-defined interval (BR-002) |
| `released_at` | timestamptz | NULL | |
| `status` | text | NOT NULL, `CHECK IN ('ACTIVE','EXPIRED','RELEASED','CONSUMED')` | |

Partial unique index: at most one **live** hold per booking.

```
UNIQUE (booking_id) WHERE status = 'ACTIVE'
```

A plain `UNIQUE (booking_id)` would be wrong: after the provider expires a hold
and the passenger re-holds, the old row must remain as history. The partial index
allows that while still preventing two live holds.

### 5.4 `cancellation` — added at Stage 6

The Stage 4 design represented a cancellation only as a `booking` status change
plus a `refund` row. That loses the **quote the passenger was shown before
confirming** — eligibility, fee and refundable amount (FR-312) — and leaves a
refused cancellation with nowhere to live except a free-text event.

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `cancellation_id` | uuid | PK | |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `requested_by` | uuid | FK → `account`, NULL | NULL when system-initiated |
| `actor_role` | text | NOT NULL, `CHECK IN ('PASSENGER','OPERATOR','SYSTEM')` | |
| `reason` | text | NOT NULL, `CHECK IN ('PASSENGER_REQUEST','OPERATOR_ACTION','FULFILMENT_FAILED','EXPIRY')` | |
| `status` | text | NOT NULL, `CHECK IN ('QUOTED','REQUESTED','ACCEPTED','REFUSED','COMPLETED')` | |
| `fee_minor` | bigint | NOT NULL, `CHECK (>= 0)` | Quoted charge |
| `refundable_minor` | bigint | NOT NULL, `CHECK (>= 0)` | Quoted refund |
| `policy_ref` | text | NULL | Provider policy identifier used for the quote |
| `provider_cancellation_ref` | text | NULL | Provider's confirmation |
| `quoted_at` | timestamptz | NOT NULL | When the passenger was shown the terms |
| `decided_at` | timestamptz | NULL | Accepted or refused |
| `completed_at` | timestamptz | NULL | Refund settled |

Partial unique index: at most one accepted cancellation per booking.

```
UNIQUE (booking_id) WHERE status IN ('ACCEPTED','COMPLETED')
```

Refused and abandoned quotes stay as history, so a passenger who is told "no"
today and "yes" tomorrow has both answers recorded.

**Why a table and not a status.** A refused cancellation is not a booking state —
the booking is still `CONFIRMED`. It is an event with a quoted price, and the
quote is evidence. Conflating the two would make FR-312 unprovable.

## 6. Money and fulfilment

### 6.1 `payment_intent`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `payment_intent_id` | uuid | PK | |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `gateway` | text | NOT NULL DEFAULT `sslcommerz` | ADR-A07 |
| `provider_tran_id` | text | UNIQUE, NOT NULL | Our `tran_id`, sent to the gateway |
| `amount_minor` | bigint | NOT NULL, `CHECK (> 0)` | Must equal `booking.total_minor` |
| `currency` | char(3) | NOT NULL, `CHECK (= 'BDT')` | |
| `status` | text | NOT NULL, `CHECK IN ('CREATED','REDIRECTED','PAID','FAILED','EXPIRED')` | |
| `gateway_page_url` | text | NULL | Short-lived; never logged |
| `created_at` / `paid_at` | timestamptz | `created_at` NOT NULL | |

Partial unique index: one `PAID` intent per booking.

```
UNIQUE (booking_id) WHERE status = 'PAID'
```

Retries are allowed; two successful payments are not. **Assumption A-DB-05.**

### 6.2 `payment_event`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `payment_event_id` | bigint | PK, identity | |
| `payment_intent_id` | uuid | FK → `payment_intent`, NOT NULL | |
| `provider_event_key` | text | UNIQUE, NOT NULL | `val_id`, or `tran_id:status` |
| `event_type` | text | NOT NULL, `CHECK IN ('IPN','VALIDATION','QUERY')` | |
| `outcome` | text | NOT NULL, `CHECK IN ('PAID','FAILED','CANCELLED','PENDING','REJECTED')` | |
| `amount_minor` | bigint | NULL, `CHECK (>= 0)` | As validated by the gateway |
| `payload_redacted` | jsonb | NOT NULL | **Card fields stripped** (FR-411) |
| `received_at` / `processed_at` | timestamptz | `received_at` NOT NULL | |

`provider_event_key` is the replay defence: a duplicate IPN inserts nothing.

**Redaction rule.** `card_no`, `card_brand`, `card_issuer` and any PAN-like field
are removed at the adapter boundary. The database never sees them, so a leak
here is impossible by construction rather than by care.

### 6.3 `refund` and `ledger_entry`

| `refund` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `refund_id` | uuid | PK | |
| `payment_intent_id` | uuid | FK → `payment_intent`, NOT NULL | |
| `booking_id` | uuid | FK → `booking`, NOT NULL | |
| `cancellation_id` | uuid | FK → `cancellation`, NULL | Set when a cancellation caused it |
| `amount_minor` | bigint | NOT NULL, `CHECK (> 0)` | |
| `reason` | text | NOT NULL, `CHECK IN ('CANCELLATION','FULFILMENT_FAILED','EXPIRED')` | |
| `status` | text | NOT NULL, `CHECK IN ('PENDING','SUBMITTED','SETTLED','FAILED')` | |
| `provider_refund_trans_id` | text | UNIQUE, NOT NULL | Idempotency key at gateway |
| `provider_bank_tran_id` | text | NULL | Required by the refund API (ADR-A07) |
| `requested_at` / `settled_at` | timestamptz | `requested_at` NOT NULL | |

Partial unique index: one refund per payment intent per reason.

```
UNIQUE (payment_intent_id, reason) WHERE status <> 'FAILED'
```

A cancellation-caused refund must name its cancellation:

```
CHECK (reason <> 'CANCELLATION' OR cancellation_id IS NOT NULL)
```

**`provider_bank_tran_id` is mandatory in practice** even though nullable in the
schema: the gateway keys refunds on it, so it must be captured at validation
time and never back-filled from memory.

| `ledger_entry` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `entry_id` | bigint | PK, identity | |
| `booking_id` | uuid | FK → `booking`, NULL | NULL for adjustments |
| `entry_type` | text | NOT NULL, `CHECK IN ('CHARGE','REFUND','FEE','ADJUSTMENT')` | |
| `amount_minor` | bigint | NOT NULL | Signed: credit positive |
| `currency` | char(3) | NOT NULL, `CHECK (= 'BDT')` | |
| `reference_type` / `reference_id` | text | NOT NULL | e.g. `payment_intent`, `refund` |
| `occurred_at` | timestamptz | NOT NULL | Business time |
| `created_at` | timestamptz | NOT NULL | System time |

Append-only. A correction is a compensating entry, never an edit. This is what
makes NFR-403 (zero unexplained reconciliation differences) auditable rather
than aspirational.

### 6.4 `ticket` and `ticket_document`

| `ticket` | Type | Constraints |
| --- | --- | --- |
| `ticket_id` | uuid | PK |
| `booking_id` | uuid | FK → `booking`, NOT NULL |
| `booking_item_id` | uuid | FK → `booking_item`, UNIQUE, NOT NULL |
| `ticket_number` | text | UNIQUE, NOT NULL |
| `status` | text | NOT NULL, `CHECK IN ('ISSUED','REISSUED','VOID')` |
| `issued_at` | timestamptz | NOT NULL |

| `ticket_document` | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `document_id` | uuid | PK | |
| `ticket_id` | uuid | FK → `ticket`, NOT NULL | |
| `storage_key` | text | NOT NULL | Object storage path, in-country |
| `format` | text | NOT NULL, `CHECK (= 'PDF')` | |
| `checksum` | text | NOT NULL | Detects tampering |
| `superseded_by` | uuid | FK → `ticket_document`, NULL | Re-issue chain |
| `generated_at` | timestamptz | NOT NULL | |

## 7. Platform tables

| Table | Key columns | Purpose |
| --- | --- | --- |
| `outbox` | `outbox_id`, `topic`, `aggregate_type`, `aggregate_id`, `payload`, `status`, `attempts`, `next_attempt_at`, `dedupe_key` UNIQUE | Transactional outbox (FR-603) |
| `delivery_attempt` | `attempt_id`, `outbox_id`, `channel`, `provider_ref`, `status`, `error_code` | Per-attempt delivery evidence |
| `idempotency_key` | `key` PK, `scope`, `request_hash`, `response_snapshot`, `status`, `expires_at` | FR-306, FR-404 |
| `audit_entry` | `entry_id` bigint, `actor_type`, `actor_id`, `action`, `target_type`, `target_id`, `before`, `after`, `correlation_id`, `created_at` | FR-805/806/906, append-only |
| `configuration` | `key` PK, `value` jsonb, `updated_by`, `updated_at` | FR-803; secrets **never** stored here |
| `provider_sync_state` | `resource` PK, `last_synced_at`, `cursor`, `status` | Catalogue mirror freshness (FR-704, NFR-206) |

`idempotency_key` and `audit_entry` carry no foreign keys by design: they must
survive deletion of the rows they refer to. The record of an action is more
durable than the thing acted on.

## 8. The route, segment and seat model

This is the part of the schema that decides whether the product works.

### 8.1 Segment arithmetic

A journey is identified by a **service** and the pair `(from_seq, to_seq)` on
that service's route. Segments are half-open intervals `[from_seq, to_seq)` so
that station N→N+1 is one unit and adjacency never double-counts a station.

```
Route: Dhaka(1) ── Comilla(2) ── Chattogram(3)          [illustrative only]

A: Dhaka→Chattogram  = [1,3)
B: Dhaka→Comilla     = [1,2)   ─┐
C: Comilla→Chattogram= [2,3)   ─┴─ A ⊃ B and C, B ∩ C = ∅
```

`B` and `C` do not overlap, so **one physical seat can carry two passengers on
the same service** if the provider allows it. `A` overlaps both, so it blocks
the seat for the whole run. Whether that is permitted is settled in §8.5.

### 8.2 Why this is a table and not a calculation

Segment overlap must be enforced by the database, not by application code,
because two API instances can accept the same seat concurrently. PostgreSQL
range types plus an exclusion constraint make that a physical impossibility
rather than a race to be debugged later.

### 8.3 `seat_occupancy`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `occupancy_id` | uuid | PK | |
| `service_id` | uuid | FK → `service`, NOT NULL | |
| `seat_id` | uuid | FK → `seat`, NOT NULL | |
| `from_seq` / `to_seq` | smallint | NOT NULL, `CHECK (from_seq < to_seq)` | |
| `status` | text | NOT NULL, `CHECK IN ('HELD','CONFIRMED','RELEASED','EXPIRED')` | |
| `booking_item_id` | uuid | FK → `booking_item`, NULL while held | |
| `expires_at` | timestamptz | NULL | Mirrors the provider hold |

Design constraint — declared when implementation is approved, **not executed in
this stage**:

```
EXCLUDE USING gist (
  seat_id   WITH =,
  service_id WITH =,
  int4range(from_seq, to_seq) WITH &&
) WHERE (status IN ('HELD', 'CONFIRMED'))
```

Requires the `btree_gist` extension for the equality columns. The partial
predicate means released and expired rows stay for history without blocking
reuse.

### 8.4 `class_pool_occupancy` (Q-20 fallback)

If the provider exposes only class-level availability, physical seats do not
exist in our data. The same guarantee is then expressed as counters:

| Column | Type | Constraints |
| --- | --- | --- |
| `pool_id` | uuid | PK |
| `service_id` | uuid | FK → `service`, NOT NULL |
| `travel_class_id` | uuid | FK → `travel_class`, NOT NULL |
| `from_seq` / `to_seq` | smallint | NOT NULL, `CHECK (from_seq < to_seq)` |
| `capacity` | smallint | NOT NULL, `CHECK (> 0)` |
| `held_count` / `confirmed_count` | smallint | NOT NULL DEFAULT 0, `CHECK (>= 0)` |

`CHECK (held_count + confirmed_count <= capacity)`.

`UNIQUE (service_id, travel_class_id, from_seq, to_seq)`.

Concurrency uses `SELECT ... FOR UPDATE` on the pool row plus the check
constraint. This is weaker than an exclusion constraint — it serialises writes
on a popular segment — so it is the fallback, not the preference.

**Which mode is active is decided by Q-20, not by the schema.**

### 8.5 NFR-401 versus segment reuse — decided

Decided 2026-12-02: the MVP honours NFR-401 literally (whole-journey
occupancy). The two statements cannot both hold, so the segment model is
deferred:

| Source | Statement |
| --- | --- |
| **NFR-401** (approved) | "A seat can belong to at most one confirmed booking; the database enforces this." |
| **Segment model** (§8.1) | The same seat may belong to two bookings on disjoint segments. |

Under a literal reading, passenger B (`[1,2)`) and passenger C (`[2,3)`) may not
both exist. Under the segment model they may.

**Decision: honour NFR-401 literally.**

- Occupancy rows are written with the full journey range `[1, last)` regardless
  of the passenger's own segment, so one seat = one confirmed booking.
- This is simpler, needs no amendment, and matches the approved requirement.
- Cost: a seat freed at an intermediate station cannot be resold by us. If the
  provider resells it independently, our mirror simply shows it occupied — a
  safe divergence, not a double sale.

Segment reuse becomes a **post-MVP capability**, enabled only when:

1. the owner amends NFR-401 to "at most one confirmed booking per seat per
   overlapping segment", and
2. the provider confirms it supports segment-level allocation (Q-DB-03).

The schema supports both; only the write rule changes. This is why the range
column exists even though the MVP always writes `[1, last)` — the cheap time to
model a domain correctly is before data exists.

### 8.6 Availability calculation

**Seat mode**, for a requested service and segment `[a, b)`:

```
available seats =
  seats on coaches of (service, travel_class)
  minus seats having any occupancy row
        with overlapping int4range and status in ('HELD','CONFIRMED')
```

Expressed as a set difference, this is one index-driven query, not a loop: the
exclusion index answers "is this seat free for this interval" directly.

**Pool mode:**

```
available = capacity − held_count − confirmed_count
```

for the pool row covering the requested segment. A journey spanning multiple
segments requires the **minimum** across them, because the bottleneck segment
governs the whole trip.

**Display versus authority** — two different questions, deliberately separated:

| Question | Answer source | Freshness |
| --- | --- | --- |
| "What should I show the passenger?" | `availability_mirror` / Redis snapshot | TTL-bound (FR-205, NFR-206) |
| "Will the provider sell me this seat?" | Provider hold call | Authoritative, per attempt |

| `availability_mirror` | Type | Constraints |
| --- | --- | --- |
| `service_id` | uuid | FK → `service`, part of PK |
| `travel_class_id` | uuid | FK → `travel_class`, part of PK |
| `from_seq` / `to_seq` | smallint | part of PK |
| `seats_available` | smallint | NOT NULL, `CHECK (>= 0)` |
| `captured_at` | timestamptz | NOT NULL |
| `source` | text | NOT NULL, `CHECK IN ('PROVIDER','LOCAL')` |

Primary key `(service_id, travel_class_id, from_seq, to_seq)`; upserted on every
sync, never appended.

`availability_mirror` is a cache with a `captured_at` column and no history. It
is never used to confirm a booking — only to avoid showing a passenger a journey
that is obviously full. **Display availability is a hint; the hold is the
decision.** This distinction is what prevents the classic "sold out after
payment" failure.

## 9. Constraint catalogue

Constraints are the design. Application code is a convenience layer over them.

### 9.1 Primary keys

Every table has one. `uuid` (application-generated, v7-style time-ordered) for
entity tables; `bigint identity` for append-only high-volume tables where a
sequential key is cheaper and ordering is useful.

### 9.2 Unique constraints

| Table | Constraint | Purpose |
| --- | --- | --- |
| `station` | `(code)` | Provider identity |
| `train` | `(train_number)` | Provider identity |
| `route` | `(code)` | Provider identity |
| `route_station` | `(route_id, sequence_no)` | One station per position |
| `route_station` | `(route_id, station_id)` | No repeated station (A-DB-01) |
| `schedule` | `(provider_schedule_ref)` | Provider identity |
| `service` | `(schedule_id, service_date)` | One run per date |
| `travel_class` | `(code)` | Provider identity |
| `coach` | `(service_id, coach_number)` | One coach per service |
| `seat` | `(coach_id, seat_number)` | One seat per coach |
| `fare` | `(route_id, from, to, class, valid_from)` | One price per version |
| `account` | `(mobile)`, `(email)` | Login identity |
| `passenger_profile` | `(account_id)` | One profile per account |
| `credential` | `(account_id, type)` | One password, one TOTP |
| `session` | `(token_hash)` | Token lookup |
| `booking` | `(reference)` | Passenger-facing lookup |
| `payment_intent` | `(provider_tran_id)` | Callback routing |
| `payment_event` | `(provider_event_key)` | Replay defence |
| `refund` | `(provider_refund_trans_id)` | Gateway idempotency |
| `ticket` | `(ticket_number)`, `(booking_item_id)` | One ticket per passenger |
| `outbox` | `(dedupe_key)` | Enqueue twice, send once |

### 9.3 Partial unique indexes

These express "at most one live X per Y", which a plain unique constraint cannot.

| Table | Index | Meaning |
| --- | --- | --- |
| `payment_intent` | `(booking_id) WHERE status = 'PAID'` | One successful payment per booking |
| `refund` | `(payment_intent_id, reason) WHERE status <> 'FAILED'` | One live refund per reason |
| `hold` | `(booking_id) WHERE status = 'ACTIVE'` | One live hold per booking |
| `cancellation` | `(booking_id) WHERE status IN ('ACCEPTED','COMPLETED')` | One accepted cancellation |

### 9.4 Check constraints

Every enumerated column carries a `CHECK IN (...)`. Beyond those:

| Table | Check | Why |
| --- | --- | --- |
| `account` | `mobile IS NOT NULL OR email IS NOT NULL` | A login with no identity is unusable |
| `account` | `failed_login_count >= 0` | Counters cannot go negative |
| `booking_item` | `from_seq < to_seq` | A zero-length journey is not a journey |
| `seat_occupancy` | `from_seq < to_seq` | Same |
| `class_pool_occupancy` | `held_count + confirmed_count <= capacity` | Never oversell a pool |
| `fare` | `amount_minor >= 0` | A negative fare is a data error, not a discount |
| `ledger_entry` | `amount_minor <> 0` | A zero entry records nothing |
| `schedule` | `valid_to >= valid_from` | Empty validity window is meaningless |
| `session` | `expires_at > created_at` | A session that expires on creation is a bug |
| `booking` | `total_minor >= 0` | Total is a sum of non-negative fares |
| `refund` | `reason <> 'CANCELLATION' OR cancellation_id IS NOT NULL` | A cancellation refund must cite its cancellation |

### 9.5 Exclusion constraint

One, and it is the reason the inventory model works:

```
seat_occupancy: EXCLUDE USING gist (
  seat_id WITH =, service_id WITH =, int4range(from_seq, to_seq) WITH &&
) WHERE (status IN ('HELD','CONFIRMED'))
```

It enforces "no two live occupancy rows for the same seat and service overlap".
Everything else — provider holds, payment, ticketing — is sequencing around it.

### 9.6 Foreign key actions

| Relationship | On delete | Why |
| --- | --- | --- |
| Catalogue → children | `RESTRICT` | Never silently delete a route with services |
| Booking → items/events | `RESTRICT` | Bookings are financial records |
| Booking → payment/refund/ledger | `RESTRICT` | Money rows outlive intent |
| Account → booking | `RESTRICT` | Deletion is anonymisation, not cascade |
| Ticket → document | `RESTRICT` | Evidence chain |
| `ticket_document.superseded_by` | `SET NULL` | Breaking the chain must be explicit |

**No `ON DELETE CASCADE` anywhere.** Cascading deletes are how audit trails
disappear, and this system's audit trail is a legal artefact.

## 10. Data types and why

| Choice | Rationale | Rejected alternative |
| --- | --- | --- |
| `uuid` (v7) for entity PKs | Safe to expose in URLs; generated before insert; time-ordered avoids index bloat | `bigint` leaks volume and complicates client-side creation |
| `bigint identity` for append-only tables | Cheaper, narrower, naturally ordered for range scans | `uuid` adds 12 bytes per row for no benefit |
| `bigint` minor units for money | Exact arithmetic; no rounding drift (NFR-405) | `numeric` is exact but slower and invites accidental decimals; `float` is simply wrong |
| `text` + `CHECK` for enums | Adding a value is a normal migration; the list is readable in the schema | Native enums require `ALTER TYPE` and are awkward to remove values from |
| `timestamptz` | Stores UTC, renders local; avoids DST ambiguity | `timestamp` silently loses the offset |
| `date` for service dates | A train runs on a calendar date, not an instant | `timestamptz` would invite timezone bugs in "which day is this train" |
| `char(3)` for currency | Fixed-width ISO code with a `CHECK` | `text` allows `'BDT '` |
| `smallint` for sequence numbers | Bounded and compact; a route will never exceed 32,767 stops | `integer` wastes space in every index |
| `jsonb` for snapshots/payloads | Queryable if needed, compact storage, indexable | `json` preserves whitespace nobody needs |
| `numeric(7,2)` for distance | Exact, bounded | `float` accumulates error over sums |

## 11. Normalisation

Third normal form is the default, with five deliberate exceptions — each is a
snapshot or an audit artefact, never a convenience:

| Denormalisation | Why it is correct here |
| --- | --- |
| `booking.fare_snapshot` | Prices and times **as sold** must survive later catalogue edits |
| `booking.total_minor` | Stored total is the amount charged; recomputing from mutable rows would rewrite history |
| `coach.seat_count` | Avoids counting seats on every availability query; kept consistent by trigger |
| `availability_mirror` | A cache by definition; normalising it would defeat its purpose |
| `cancellation.fee_minor` / `refundable_minor` | The quote the passenger accepted, preserved even if policy changes |

Everything else (route stations, fares, coaches, seats) is fully normalised —
duplicating station names or fare rules across bookings would guarantee drift.

## 12. Data retention

Proposed values. PDPO requires processing records for at least 5 years
(NFR-607); Q-15a is open on whether logs and backups count as stored personal
data, so log periods are marked provisional.

| Data | Retention | Then | Basis |
| --- | --- | --- | --- |
| `booking`, `booking_item`, `ticket`, `ticket_document` | 5 years after travel date | Anonymise PII, keep financial shell | NFR-607 (minimum 5 years); tax-specific period unverified |
| `cancellation` | 5 years | Keep (evidence of quote and decision) | FR-312, NFR-607 |
| `ledger_entry`, `payment_intent`, `payment_event`, `refund` | 5 years | Keep (no PII beyond references) | NFR-403, NFR-607 |
| `audit_entry` | 5 years | Keep | FR-806 |
| `consent` | Life of account + 5 years | Keep as evidence | FR-901 |
| `account`, `passenger_profile` | Until deletion + 30-day grace | Hard delete or irreversible anonymisation | FR-903 |
| `session` | 30 days after expiry | Delete | Security hygiene |
| `idempotency_key` | 7 days | Delete | Replay window only |
| `outbox`, `delivery_attempt` | 90 days | Delete | Debugging window |
| `payment_event.payload_redacted` | 5 years | Keep | Dispute evidence |
| `availability_mirror` | Overwritten per sync | — | Not history |
| Application logs | 30 days (**proposed**) | Delete | Q-15a open |
| Traces | 14 days (**proposed**) | Delete | Q-15a open |
| OTP challenges | 5 minutes after use or expiry | Delete | Security hygiene |

Retention is enforced by scheduled jobs (FR-904), not by manual action. Every
job writes an `audit_entry` so deletion itself is evidenced.

**Deletion is not the same as forgetting.** Where a retention obligation
applies, the row survives with PII replaced (name → `REDACTED`, mobile → null,
`account_id` → pseudonym). The passenger is told this explicitly (FR-903).

## 13. Assumptions raised by this design

| ID | Assumption | If false |
| --- | --- | --- |
| A-DB-01 | A route never calls the same station twice | Uniqueness rule changes; need a stop-sequence key |
| A-DB-02 | Seats are per service, not per date-independent coach | Coach/seat identity model changes |
| A-DB-03 | Segment reuse is permitted by the provider | Occupancy stays whole-journey; range fixed to `[1, last)` |
| A-DB-04 | Fares are provider data per OD pair and class | Fare computation moves into our domain — a significant scope change |
| A-DB-05 | One payment intent may be retried, but only one can be `PAID` | Payment model needs multi-charge handling |
| A-DB-06 | Refund is always to the original instrument, one per cancellation | Partial/multi-refund support required |
| A-DB-07 | The provider returns a cancellation quote before confirming | Eligibility must be computed by us — a business-rule change |

## 14. Related documents

- [`ER_DIAGRAM.md`](ER_DIAGRAM.md) — shape and cardinality
- [`DATABASE_RELATIONSHIPS.md`](DATABASE_RELATIONSHIPS.md) — relationship and FK rules
- [`INDEXING_STRATEGY.md`](INDEXING_STRATEGY.md) — indexes and query paths
- [`TRANSACTION_DESIGN.md`](TRANSACTION_DESIGN.md) — boundaries and concurrency
- [`../05-architecture/SYSTEM_ARCHITECTURE.md`](../05-architecture/SYSTEM_ARCHITECTURE.md)
- [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md)
