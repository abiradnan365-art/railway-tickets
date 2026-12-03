# Database Relationships — Railway Ticket Booking System

**Status:** Approved — 2026-12-02
**Stage:** 6 (Database Engineering)
**Date:** 2026-12-02
**Companion to:** [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md)

---

## 1. How to read this document

[`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) defines what each table contains.
[`ER_DIAGRAM.md`](ER_DIAGRAM.md) draws the shape. This document states the rules
between tables: cardinality, optionality, what happens on delete, and — most
importantly — which invariants the database enforces and which it cannot.

A foreign key is only the beginning of a relationship. The interesting part is
everything a foreign key does not say.

---

## 2. Cardinality notation

| Notation | Meaning |
| --- | --- |
| `1 : 1` | Exactly one child for each parent |
| `1 : 0..1` | At most one child, and its absence is meaningful |
| `1 : N` | One or more children |
| `1 : 0..N` | Any number of children, including none |
| `N : N` | Resolved by a join table, never by array columns |

The symbol after `:` describes the child side for a given parent. `1 : N` does
**not** promise that every parent has a child — it states the maximum, and §6
records where a minimum is required but not enforced.

---

## 3. Catalogue and reference relationships

These tables mirror provider data. We do not own the truth here; we own a
faithful copy with enough structure to price and display a journey.

| Parent | Child | Cardinality | Optionality | FK column | On delete |
| --- | --- | --- | --- | --- | --- |
| `route` | `route_station` | 1 : N (≥ 2) | Child required | `route_id` | `RESTRICT` |
| `station` | `route_station` | 1 : N | Child optional | `station_id` | `RESTRICT` |
| `train` | `schedule` | 1 : N | Child optional | `train_id` | `RESTRICT` |
| `route` | `schedule` | 1 : N | Child optional | `route_id` | `RESTRICT` |
| `schedule` | `service` | 1 : N | Child optional | `schedule_id` | `RESTRICT` |
| `service` | `coach` | 1 : N | Child optional | `service_id` | `RESTRICT` |
| `travel_class` | `coach` | 1 : N | Child optional | `travel_class_id` | `RESTRICT` |
| `coach` | `seat` | 1 : N | Child optional | `coach_id` | `RESTRICT` |
| `route` | `fare` | 1 : N | Child optional | `route_id` | `RESTRICT` |
| `station` | `fare.from_station_id` | 1 : N | Child optional | `from_station_id` | `RESTRICT` |
| `station` | `fare.to_station_id` | 1 : N | Child optional | `to_station_id` | `RESTRICT` |
| `travel_class` | `fare` | 1 : N | Child optional | `travel_class_id` | `RESTRICT` |

### 3.1 Why `RESTRICT` everywhere here

A route with services is history. Deleting it would orphan every booking that
travelled on it and silently change what past passengers were sold. Retiring a
route means setting `is_active = false`, not deleting rows. `RESTRICT` makes
that the only path.

### 3.2 `route_station` is an ordered child, not a set

`UNIQUE (route_id, sequence_no)` makes the order explicit and gap-free per
route. The relationship is **ordered**: `route_station` rows are only meaningful
in `sequence_no` order, and every segment calculation depends on that order
being stable. Renumbering an existing route is therefore a data migration, not
an edit.

`UNIQUE (route_id, station_id)` additionally forbids a route visiting the same
station twice. That is **assumption A-DB-01**; if a real service is a loop, the
constraint must be relaxed to `(route_id, sequence_no)` alone and the fare model
must gain a stop reference rather than a station reference.

### 3.3 `fare` has two station references, and neither is the route's endpoints

A fare is keyed by `(route_id, from_station_id, to_station_id, travel_class_id,
valid_from)`. Both stations must appear on that route, but a foreign key cannot
express "appears on the route" — it only checks that the station exists. This is
a **non-FK invariant** (§6.1).

Fares are versioned by `valid_from`, never updated in place, so a booking made
last month still resolves to the price that was actually charged. Historical
resolution is by `booking.fare_snapshot`, not by re-querying `fare`.

---

## 4. Inventory relationships

Inventory is where the database earns its keep. Everything else could be built
with careful application code; this cannot.

| Parent | Child | Cardinality | Optionality | FK column | On delete |
| --- | --- | --- | --- | --- | --- |
| `service` | `seat_occupancy` | 1 : N | Child optional | `service_id` | `RESTRICT` |
| `seat` | `seat_occupancy` | 1 : N | Child optional | `seat_id` | `RESTRICT` |
| `booking_item` | `seat_occupancy` | 1 : 0..1 | Child optional | `booking_item_id` | `RESTRICT` |
| `service` | `class_pool_occupancy` | 1 : N | Child optional | `service_id` | `RESTRICT` |
| `travel_class` | `class_pool_occupancy` | 1 : N | Child optional | `travel_class_id` | `RESTRICT` |
| `service` | `availability_mirror` | 1 : N | Child optional | `service_id` | `RESTRICT` |
| `travel_class` | `availability_mirror` | 1 : N | Child optional | `travel_class_id` | `RESTRICT` |

### 4.1 `booking_item` → `seat_occupancy` is optional by design

An occupancy row exists from the moment a hold is granted, **before** a
`booking_item` necessarily exists in final form, and it may exist with
`booking_item_id` NULL while the hold is live. The relationship is therefore
`1 : 0..1` from the item side and nullable on the occupancy side.

Two rules keep this from becoming mush:

1. A `CONFIRMED` occupancy row **must** have a `booking_item_id`. This is
   enforced by a check constraint:
   `CHECK (status <> 'CONFIRMED' OR booking_item_id IS NOT NULL)`.
2. A `booking_item` with a `seat_id` **must** have exactly one live occupancy
   row for that seat and service. This is a non-FK invariant (§6.2).

The first is in the schema; the second is checked inside the fulfilment
transaction and covered by the concurrency tests in
[`TRANSACTION_DESIGN.md`](TRANSACTION_DESIGN.md) §12.

### 4.2 `seat_occupancy` is not a child of `booking`

It is tempting to hang occupancy directly off `booking`. That would be wrong:
occupancy is a property of **a seat on a service over a segment**, and a booking
may contain several passengers on different seats. The link goes through
`booking_item`, which is the passenger-level unit.

### 4.3 The exclusion constraint is a relationship, not an index

The constraint

```
EXCLUDE USING gist (
  seat_id WITH =,
  service_id WITH =,
  int4range(from_seq, to_seq) WITH &&
) WHERE (status IN ('HELD','CONFIRMED'))
```

is a statement about **pairs of rows in the same table**: no two live rows may
overlap for the same seat and service. It is the only place in the schema where
a row's validity depends on its siblings, and it is deliberately the only one —
range overlap is exactly the class of rule that application code gets wrong
under concurrency.

### 4.4 `class_pool_occupancy` is the fallback, and it is weaker

If Q-20 resolves to class-level availability, there are no physical seats. The
relationship becomes aggregate: one pool row per `(service, class, segment)`,
with `held_count + confirmed_count <= capacity`.

The database still enforces the ceiling, but only via `SELECT ... FOR UPDATE` on
the pool row. Two concurrent holds on the same popular segment serialise. That
is correct but slower, and it is why pool mode is the fallback rather than the
default.

### 4.5 `availability_mirror` is a cache, not a relationship of record

It has foreign keys to `service` and `travel_class` for integrity, but nothing
else in the system may treat it as authoritative. It is upserted, never
appended; it has no history and no booking link. A missing row means "we do not
know", not "sold out".

---

## 5. Commerce relationships

| Parent | Child | Cardinality | Optionality | FK column | On delete |
| --- | --- | --- | --- | --- | --- |
| `account` | `passenger_profile` | 1 : 0..1 | Child optional | `account_id` | `RESTRICT` |
| `account` | `credential` | 1 : N | Child optional | `account_id` | `RESTRICT` |
| `account` | `session` | 1 : N | Child optional | `account_id` | `RESTRICT` |
| `account` | `consent` | 1 : N | Child optional | `account_id` | `RESTRICT` |
| `account` | `booking` | 1 : N | Child optional | `account_id` | `RESTRICT` |
| `service` | `booking` | 1 : N | Child optional | `service_id` | `RESTRICT` |
| `travel_class` | `booking` | 1 : N | Child optional | `travel_class_id` | `RESTRICT` |
| `booking` | `booking_item` | 1 : N (≥ 1) | Child required | `booking_id` | `RESTRICT` |
| `booking` | `booking_event` | 1 : N (≥ 1) | Child required | `booking_id` | `RESTRICT` |
| `booking` | `hold` | 1 : 0..1 | Child optional | `booking_id` | `RESTRICT` |
| `booking` | `cancellation` | 1 : 0..N | Child optional | `booking_id` | `RESTRICT` |
| `account` | `cancellation.requested_by` | 1 : 0..N | Child optional | `requested_by` | `RESTRICT` |

### 5.1 `account` → `booking` is `RESTRICT`, and deletion is anonymisation

Deleting an account must not delete its bookings: those are financial records
with a statutory retention period (NFR-607). Account deletion (FR-903) is
implemented as:

1. `account.deleted_at = now()`, `status = 'DISABLED'`.
2. Sessions revoked, credentials destroyed.
3. `passenger_profile` PII overwritten; `booking_item.passenger_name` replaced
   with `REDACTED`.
4. `booking.account_id` retained as a pseudonymous reference.

The `RESTRICT` FK is what makes step 4 mandatory. If the FK were `CASCADE`, a
careless `DELETE FROM account` would take five years of financial history with
it.

### 5.2 `booking` → `hold` is one-to-optional, and the optionality is the point

A booking may fail before the provider ever grants a hold. Modelling the hold as
a required child would force a fake row for every failed attempt; modelling it
as a child of `booking_item` would invent per-passenger holds the provider does
not offer.

`UNIQUE (booking_id)` enforces "at most one live hold". If the provider expires
a hold and we re-hold, the old row is marked `EXPIRED` and a new row is
inserted — which means the unique constraint must be a **partial** unique index
on `status = 'ACTIVE'`, not a plain unique on `booking_id`. This is a correction
to the Stage 4 draft, where the plain unique would have blocked re-holding after
expiry.

### 5.3 `booking` → `cancellation` is one-to-many, with at most one accepted

A passenger may ask to cancel, be refused, and ask again after a policy change.
Each attempt is a row. The partial unique index

```
UNIQUE (booking_id) WHERE status IN ('ACCEPTED','COMPLETED')
```

permits many refusals and at most one successful cancellation.

`refund.cancellation_id` points back at the cancellation that caused the refund,
so the money trail and the service trail meet. It is nullable because a refund
can also arise from fulfilment failure, which is not a passenger cancellation.

### 5.4 `booking` → `booking_item` has an unenforced minimum

The database allows a booking with zero items; the application must not. A
`CHECK` cannot count children, and a trigger that did would fire on every
insert, including the legitimate intermediate state during creation. The
invariant is: **a booking may be created empty, but may not leave `DRAFT`
empty**. It is enforced in the state-transition layer and tested.

### 5.5 `consent` is append-only, so the relationship is a history

`account` → `consent` is 1 : N and never updated. A withdrawal is a new row with
`granted = false`. "What did the passenger consent to on date X" is answered by
the latest row with `recorded_at <= X`, which is the only defensible reading of
FR-901.

---

## 6. Money and fulfilment relationships

| Parent | Child | Cardinality | Optionality | FK column | On delete |
| --- | --- | --- | --- | --- | --- |
| `booking` | `payment_intent` | 1 : N | Child optional | `booking_id` | `RESTRICT` |
| `payment_intent` | `payment_event` | 1 : N | Child optional | `payment_intent_id` | `RESTRICT` |
| `payment_intent` | `refund` | 1 : N | Child optional | `payment_intent_id` | `RESTRICT` |
| `booking` | `refund` | 1 : N | Child optional | `booking_id` | `RESTRICT` |
| `cancellation` | `refund` | 1 : 0..N | Child optional | `cancellation_id` | `RESTRICT` |
| `booking` | `ledger_entry` | 1 : N | Child optional | `booking_id` | `RESTRICT` |
| `booking` | `ticket` | 1 : N | Child optional | `booking_id` | `RESTRICT` |
| `booking_item` | `ticket` | 1 : 0..1 | Child optional | `booking_item_id` | `RESTRICT` |
| `ticket` | `ticket_document` | 1 : N | Child optional | `ticket_id` | `RESTRICT` |
| `ticket_document` | `ticket_document` | 1 : 0..1 | Self-reference | `superseded_by` | `SET NULL` |

### 6.1 `booking` → `payment_intent` is one-to-many, but only one may be `PAID`

Retries are normal: a passenger abandons the gateway page, comes back, and pays.
That creates a second intent. Two *successful* payments are not normal, and the
partial unique index

```
UNIQUE (booking_id) WHERE status = 'PAID'
```

makes the second one impossible rather than merely unlikely.

### 6.2 `ledger_entry` has a nullable `booking_id`

Most entries belong to a booking, but reconciliation adjustments may not — a
gateway fee correction is a real entry with no passenger behind it. The FK is
nullable for that reason, and `reference_type` / `reference_id` carry the
pointer instead. Neither is a foreign key: the ledger must survive deletion of
whatever it references, which is the whole point of a ledger.

### 6.3 `ticket_document.superseded_by` is the only `SET NULL`

Re-issuing a ticket creates a new document pointing at the old one via
`superseded_by` on the **old** row. If a superseded document is ever removed for
retention reasons, the newer document must not disappear with it. `SET NULL`
breaks the chain explicitly rather than cascading a delete through evidence.

### 6.4 `ticket` has two parents, and they must agree

`ticket.booking_id` and `ticket.booking_item_id` both exist. The item already
implies the booking, so this is a deliberate denormalisation: it lets the
ticketing module query by booking without joining through items, and it makes a
ticket's ownership visible in one row.

The invariant that they agree — `ticket.booking_id = booking_item.booking_id` —
is **not** expressible as a foreign key. It is enforced by a composite foreign
key instead:

```
FOREIGN KEY (booking_id, booking_item_id)
  REFERENCES booking_item (booking_id, booking_item_id)
```

which requires a unique constraint on `booking_item (booking_id, booking_item_id)`.
That is a cheap index and it turns a silent corruption into a constraint
violation.

---

## 7. Platform relationships

| Parent | Child | Cardinality | Optionality | FK column | On delete |
| --- | --- | --- | --- | --- | --- |
| `outbox` | `delivery_attempt` | 1 : N | Child optional | `outbox_id` | `RESTRICT` |

Everything else in the platform group is intentionally unrelated:

| Table | Why no foreign keys |
| --- | --- |
| `idempotency_key` | Must outlive the response it replays, including after the referenced row is archived |
| `audit_entry` | `target_id` is polymorphic; a real FK is impossible across target types, and the audit record must survive target deletion |
| `configuration` | Keyed by name; no parent |
| `provider_sync_state` | Keyed by resource name; no parent |

`audit_entry.target_id` is the classic polymorphic reference. It is a `uuid`
with a `target_type` discriminator and **no** FK. That is not laziness: an audit
trail that disappears when its subject is deleted is not an audit trail.

---

## 8. Non-FK invariants

These are real rules that no foreign key or check constraint can express. Each
is listed with where it is enforced and how it is tested.

| # | Invariant | Why not a constraint | Enforced by |
| --- | --- | --- | --- |
| I-01 | `booking_item.(from_seq, to_seq)` lies within the service's route range | Depends on a join to `route_station` | Trigger or creation transaction; property test |
| I-02 | `fare` stations appear on `fare.route` in the correct order | Depends on a join | Catalogue sync validation; rejected at ingest |
| I-03 | A `CONFIRMED` booking has ≥ 1 `booking_item` | Counting children is not a check | State-transition guard |
| I-04 | A `CONFIRMED` booking has exactly one live `hold` or a consumed hold | Multi-row cardinality | Fulfilment transaction |
| I-05 | `booking.total_minor = SUM(booking_item.fare_minor)` at confirmation | Cross-row aggregate | Fulfilment transaction; reconciled nightly |
| I-06 | `payment_intent.amount_minor = booking.total_minor` | Cross-row equality | Payment start + validation |
| I-07 | `refund.amount_minor <= payment_intent.amount_minor − prior refunds` | Cross-row aggregate | Refund transaction with `FOR UPDATE` |
| I-08 | `seat_occupancy` segment matches its `booking_item` segment | Cross-row equality | Fulfilment transaction |
| I-09 | `ticket.booking_id` agrees with `booking_item.booking_id` | Cross-row equality | Composite FK (§6.4) |
| I-10 | A `PAID` booking is not `EXPIRED` | State machine | Transition allow-list |
| I-11 | `cancellation.fee_minor + cancellation.refundable_minor <= booking.total_minor` | Cross-row | Cancellation transaction |
| I-12 | `ledger_entry` sum per booking equals amount charged minus refunded | Aggregate | Daily reconciliation (NFR-403) |

**Design rule:** if an invariant can be a constraint, it must be. A trigger is
acceptable only where the rule spans tables. Application code is the last resort
and must be paired with a reconciliation job, because application code is
exactly what fails under concurrency.

---

## 9. Deletion and anonymisation

| Data | Deletion behaviour |
| --- | --- |
| `session` | Hard delete after expiry + 30 days |
| `idempotency_key` | Hard delete after 7 days |
| `outbox`, `delivery_attempt` | Hard delete after 90 days |
| `availability_mirror` | Overwritten; no deletion path |
| `account`, `passenger_profile` | Anonymise in place; never `DELETE` while bookings exist |
| `booking`, `booking_item` | Retained 5 years; PII fields redacted after retention |
| `cancellation`, `refund`, `ledger_entry` | Retained 5 years; never deleted |
| `audit_entry` | Retained 5 years |
| Catalogue | `is_active = false`; never deleted while referenced |

**No `ON DELETE CASCADE` exists in this schema.** That is a deliberate,
system-wide decision recorded in [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) §9.6.
Cascades are convenient right up to the moment they delete the evidence that a
passenger paid.

---

## 10. Relationship anti-patterns deliberately avoided

| Anti-pattern | What we do instead |
| --- | --- |
| Storing seat IDs as an array on `booking` | One `booking_item` per passenger, one occupancy row per seat |
| Storing passenger names as JSON on `booking` | `booking_item` rows, so each passenger is a first-class record |
| A single `status` column on `booking` with no history | `booking_event` append-only trail |
| Deleting a booking to "cancel" it | `booking.status = 'CANCELLED'` plus a `cancellation` row |
| A polymorphic `entity_id` on `ledger_entry` with an FK | `reference_type` + `reference_id`, no FK, deliberately |
| A `payments` table with one row per attempt and a boolean `success` | `payment_intent` + `payment_event`, so every gateway message is evidence |
| Cascading deletes to "clean up" | `RESTRICT` + explicit anonymisation |

---

## 11. Related documents

- [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) — columns, types, constraints
- [`ER_DIAGRAM.md`](ER_DIAGRAM.md) — Mermaid diagrams
- [`INDEXING_STRATEGY.md`](INDEXING_STRATEGY.md) — indexes supporting these joins
- [`TRANSACTION_DESIGN.md`](TRANSACTION_DESIGN.md) — how relationships are mutated safely
- [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md) — FR-312, FR-903, NFR-607
