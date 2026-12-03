# Indexing Strategy — Railway Ticket Booking System

**Status:** Approved — 2026-12-02
**Stage:** 6 (Database Engineering)
**Date:** 2026-12-02
**Engine:** PostgreSQL (ADR-A02)
**Companion to:** [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md)

---

## 1. Principles

1. **An index exists because a named query needs it.** No index is added "just in
   case". Every entry in §4 cites the query it serves.
2. **Primary keys and unique constraints are indexes.** They are listed once, in
   the constraint catalogue, and not repeated here.
3. **Foreign keys are not automatically indexed.** PostgreSQL does not create an
   index for the referencing side, and adding one to every FK is how a write-heavy
   schema becomes slow. Only FKs used for lookups or `ON DELETE` checks get an
   index, and §4 says which.
4. **Partial indexes are preferred when the query only reads a slice.** The
   majority of hot queries read live rows only — `status IN ('HELD','CONFIRMED')`,
   `status = 'PAID'`, `status = 'PENDING'`. Indexing the dead rows is waste.
5. **Every index is a write tax.** It must be justified by a read path that
   actually runs, not by a hypothetical report.

---

## 2. Query inventory

Named so that §4 can cite them. Frequencies are estimates for MVP scale and are
labelled as such.

| ID | Query | Frequency | Tables touched |
| --- | --- | --- | --- |
| Q-SEARCH | Find services for an origin/destination pair on a date | High | `route_station`, `schedule`, `service`, `availability_mirror` |
| Q-AVAIL-SEAT | Seats free on a service/class for a segment | High | `seat`, `coach`, `seat_occupancy` |
| Q-AVAIL-POOL | Pool capacity for a service/class/segment | High | `class_pool_occupancy` |
| Q-HOLD-CHECK | Does a live occupancy overlap this seat/segment? | High (write path) | `seat_occupancy` |
| Q-BOOKING-REF | Look up a booking by passenger reference | High | `booking` |
| Q-MY-BOOKINGS | List a passenger's bookings, newest first | Medium | `booking` |
| Q-BOOKING-ITEMS | Load a booking's passengers | High | `booking_item` |
| Q-BOOKING-EVENTS | Timeline for one booking | Medium | `booking_event` |
| Q-IPN-LOOKUP | Route an IPN by `tran_id` | High (external) | `payment_intent` |
| Q-PAYMENT-EVENTS | Unprocessed events for retry | Medium (job) | `payment_event` |
| Q-REFUND-QUEUE | Refunds needing submission or polling | Medium (job) | `refund` |
| Q-HOLD-SWEEP | Holds past expiry | High (job, 60 s) | `hold`, `seat_occupancy` |
| Q-OUTBOX-CLAIM | Next deliverable message | High (job) | `outbox` |
| Q-AUDIT-TARGET | Audit trail for one entity | Low | `audit_entry` |
| Q-CATALOGUE-SYNC | Changed provider records since cursor | Medium (job) | `provider_sync_state` + catalogue |
| Q-RECON-DAY | Ledger totals for a settlement date | Low (daily) | `ledger_entry` |
| Q-CANCEL-QUOTE | Existing cancellation for a booking | Low | `cancellation` |

---

## 3. Index type choices

| Type | Used for | Why |
| --- | --- | --- |
| B-tree | Equality, range, ordering | Default; correct for almost everything here |
| GiST | Range overlap | Required by the `seat_occupancy` exclusion constraint |
| Partial B-tree | Live-row queries | Smaller, hotter, and the planner prefers them |
| GIN | `jsonb` containment | **Not used in MVP** — no query filters inside payloads |
| BRIN | Huge append-only tables ordered by time | **Deferred** — see §7 |

No hash indexes, no bloom indexes. Neither solves a problem this schema has.

---

## 4. Index catalogue

### 4.1 Catalogue and search

| # | Table | Index | Type | Serves | Notes |
| --- | --- | --- | --- | --- | --- |
| IX-01 | `route_station` | `(station_id, route_id)` | btree | Q-SEARCH — find routes serving a station | The PK covers `(route_id, sequence_no)`; this is the reverse direction |
| IX-02 | `route_station` | `(route_id, sequence_no)` | btree (unique) | Segment arithmetic | Already a constraint; listed for completeness |
| IX-03 | `schedule` | `(route_id, valid_from, valid_to)` | btree | Q-SEARCH — schedules valid on a date | Range predicate on two columns |
| IX-04 | `service` | `(schedule_id, service_date)` | btree (unique) | Q-SEARCH, service resolution | Constraint |
| IX-05 | `service` | `(service_date, status)` | btree | Q-SEARCH — all services on a date | Keeps the date scan narrow |
| IX-06 | `fare` | `(route_id, from_station_id, to_station_id, travel_class_id, valid_from DESC)` | btree (unique) | Fare resolution at booking | Descending so "latest valid fare" is a first-row read |
| IX-07 | `coach` | `(service_id, travel_class_id)` | btree | Q-AVAIL-SEAT — coaches of a class | Avoids scanning all coaches of the service |
| IX-08 | `seat` | `(coach_id, seat_number)` | btree (unique) | Q-AVAIL-SEAT | Constraint |

**Deliberately absent:** an index on `station.name_en` for search. MVP search is
by station selection, not free text. If free-text station search is added, it
belongs in a trigram index (`pg_trgm`) — a separate decision, not a guess.

### 4.2 Inventory — the critical indexes

| # | Table | Index | Type | Serves | Notes |
| --- | --- | --- | --- | --- | --- |
| IX-09 | `seat_occupancy` | `EXCLUDE USING gist (seat_id WITH =, service_id WITH =, int4range(from_seq, to_seq) WITH &&) WHERE status IN ('HELD','CONFIRMED')` | GiST (exclusion) | Q-HOLD-CHECK, Q-AVAIL-SEAT | **The** constraint; also answers "is this seat free" directly |
| IX-10 | `seat_occupancy` | `(service_id, status) WHERE status IN ('HELD','CONFIRMED')` | partial btree | Q-HOLD-SWEEP, availability counts | Small: only live rows |
| IX-11 | `seat_occupancy` | `(booking_item_id) WHERE booking_item_id IS NOT NULL` | partial btree | Load occupancy for a booking | Partial because held rows may have no item yet |
| IX-12 | `seat_occupancy` | `(expires_at) WHERE status = 'HELD'` | partial btree | Q-HOLD-SWEEP (60 s job) | The sweeper must never scan history |
| IX-13 | `class_pool_occupancy` | `(service_id, travel_class_id, from_seq, to_seq)` | btree (unique) | Q-AVAIL-POOL | Constraint; equality lookup |
| IX-14 | `availability_mirror` | `(service_id, travel_class_id, from_seq, to_seq)` | btree (PK) | Q-SEARCH display | Primary key already serves it |
| IX-15 | `availability_mirror` | `(captured_at)` | btree | Staleness checks (NFR-206) | Small table; cheap |

**Why IX-09 also serves reads.** A GiST exclusion index can answer
`int4range(a,b) && int4range(from_seq,to_seq)` for a given seat and service. That
means availability is a single index probe rather than a scan over occupancy
history. The constraint and the read path share one structure, which is the main
reason the seat model is affordable.

**Why no index on `(seat_id)` alone.** It is a prefix of IX-09 and of the PK of
`seat`. A separate index would be dead weight.

### 4.3 Commerce

| # | Table | Index | Type | Serves | Notes |
| --- | --- | --- | --- | --- | --- |
| IX-16 | `booking` | `(reference)` | btree (unique) | Q-BOOKING-REF | Passenger-facing lookup |
| IX-17 | `booking` | `(account_id, created_at DESC)` | btree | Q-MY-BOOKINGS | Covering enough for the list view |
| IX-18 | `booking` | `(status, hold_expires_at) WHERE status IN ('DRAFT','PENDING_HOLD','AWAITING_PAYMENT')` | partial btree | Orphan recovery, expiry sweep | Only in-flight bookings |
| IX-19 | `booking` | `(service_id)` | btree | Operator view: bookings on a service | Needed for disruption handling |
| IX-20 | `booking_item` | `(booking_id)` | btree | Q-BOOKING-ITEMS | FK lookup; small rows |
| IX-21 | `booking_item` | `(booking_id, booking_item_id)` | btree (unique) | Composite FK target for `ticket` (§6.4 of relationships) | Required for the composite FK |
| IX-22 | `booking_event` | `(booking_id, occurred_at DESC)` | btree | Q-BOOKING-EVENTS | Newest-first timeline |
| IX-23 | `hold` | `(booking_id) WHERE status = 'ACTIVE'` | partial btree (unique) | One live hold per booking | Correction to Stage 4 plain unique |
| IX-24 | `hold` | `(expires_at) WHERE status = 'ACTIVE'` | partial btree | Q-HOLD-SWEEP | Sweeper path |
| IX-25 | `cancellation` | `(booking_id) WHERE status IN ('ACCEPTED','COMPLETED')` | partial btree (unique) | One accepted cancellation | Constraint |
| IX-26 | `cancellation` | `(booking_id, quoted_at DESC)` | btree | Q-CANCEL-QUOTE | Quote history per booking |
| IX-27 | `cancellation` | `(status) WHERE status IN ('REQUESTED','ACCEPTED')` | partial btree | Work queue for provider submission | Small |
| IX-28 | `session` | `(token_hash)` | btree (unique) | Authentication | Every request |
| IX-29 | `session` | `(account_id, expires_at)` | btree | Session listing / revocation | |
| IX-30 | `consent` | `(account_id, purpose, recorded_at DESC)` | btree | Current-consent resolution | |
| IX-31 | `passenger_profile` | `(account_id)` | btree (unique) | Profile load | Constraint |

**Why IX-20 and IX-21 are not merged.** IX-21 exists solely as the parent side
of a composite foreign key; it happens to also serve `booking_id` lookups, but
its column order is dictated by the FK, not the query. IX-20 remains because
`booking_id` alone is the dominant filter and the planner should not depend on a
two-column index for it.

### 4.4 Money

| # | Table | Index | Type | Serves | Notes |
| --- | --- | --- | --- | --- | --- |
| IX-32 | `payment_intent` | `(provider_tran_id)` | btree (unique) | Q-IPN-LOOKUP | Callback routing, must be a single probe |
| IX-33 | `payment_intent` | `(booking_id) WHERE status = 'PAID'` | partial btree (unique) | One successful payment | Constraint |
| IX-34 | `payment_intent` | `(booking_id, created_at DESC)` | btree | Payment history per booking | |
| IX-35 | `payment_intent` | `(status) WHERE status IN ('CREATED','REDIRECTED')` | partial btree | Abandoned-intent cleanup | |
| IX-36 | `payment_event` | `(provider_event_key)` | btree (unique) | Replay defence | Constraint |
| IX-37 | `payment_event` | `(payment_intent_id, received_at)` | btree | Event history per intent | |
| IX-38 | `payment_event` | `(processed_at) WHERE processed_at IS NULL` | partial btree | Q-PAYMENT-EVENTS retry job | Only unprocessed rows |
| IX-39 | `refund` | `(provider_refund_trans_id)` | btree (unique) | Gateway idempotency | Constraint |
| IX-40 | `refund` | `(status, requested_at) WHERE status IN ('PENDING','SUBMITTED')` | partial btree | Q-REFUND-QUEUE | The poller's only query |
| IX-41 | `refund` | `(payment_intent_id, reason) WHERE status <> 'FAILED'` | partial btree (unique) | One live refund per reason | Constraint |
| IX-42 | `refund` | `(cancellation_id) WHERE cancellation_id IS NOT NULL` | partial btree | Trace refund from cancellation | |
| IX-43 | `ledger_entry` | `(booking_id, occurred_at)` | btree | Booking ledger view | |
| IX-44 | `ledger_entry` | `(occurred_at)` | btree | Q-RECON-DAY | Daily settlement range scan |
| IX-45 | `ledger_entry` | `(reference_type, reference_id)` | btree | Trace an entry to its cause | |

**IX-44 is the index that decides reconciliation cost.** A daily settlement
compare reads one day of ledger entries. Without this index it is a full scan of
an append-only table that grows forever — which is exactly the table you cannot
afford to scan.

### 4.5 Fulfilment and platform

| # | Table | Index | Type | Serves | Notes |
| --- | --- | --- | --- | --- | --- |
| IX-46 | `ticket` | `(ticket_number)` | btree (unique) | Ticket lookup at the gate | Constraint |
| IX-47 | `ticket` | `(booking_id)` | btree | All tickets for a booking | |
| IX-48 | `ticket` | `(booking_item_id)` | btree (unique) | One ticket per passenger | Constraint |
| IX-49 | `ticket_document` | `(ticket_id, generated_at DESC)` | btree | Latest document | |
| IX-50 | `outbox` | `(status, next_attempt_at) WHERE status IN ('PENDING','RETRY')` | partial btree | Q-OUTBOX-CLAIM | The dispatcher's hot path |
| IX-51 | `outbox` | `(dedupe_key)` | btree (unique) | Enqueue twice, send once | Constraint |
| IX-52 | `outbox` | `(aggregate_type, aggregate_id)` | btree | Trace messages for an aggregate | |
| IX-53 | `delivery_attempt` | `(outbox_id, attempted_at DESC)` | btree | Delivery history | |
| IX-54 | `audit_entry` | `(target_type, target_id, created_at DESC)` | btree | Q-AUDIT-TARGET | Polymorphic lookup |
| IX-55 | `audit_entry` | `(actor_type, actor_id, created_at DESC)` | btree | "What did this admin do" (FR-806) | |
| IX-56 | `audit_entry` | `(created_at)` | btree | Retention job | |
| IX-57 | `idempotency_key` | `(expires_at)` | btree | Cleanup job | |

**IX-50 must be a partial index.** The outbox accumulates completed rows. A full
index on `(status, next_attempt_at)` would be dominated by rows that will never
be read again. The partial predicate keeps the dispatcher's working set small
and stable regardless of total volume.

---

## 5. Indexes deliberately not created

| Candidate | Why not |
| --- | --- |
| `booking_item(seat_id)` | Occupancy is the seat lookup path; a booking-item-by-seat query is not a real operation |
| `booking(total_minor)` | No query filters by amount |
| `payment_event(outcome)` | Low cardinality, no query needs it |
| `account(status)` | Table is small relative to others; a scan is fine |
| `station(name_en)` trigram | Free-text search is not in MVP scope |
| `seat_occupancy(from_seq, to_seq)` btree | Range queries are answered by the GiST index |
| Any GIN on `jsonb` payloads | No query filters inside payloads; adding GIN would double write cost for no read benefit |
| Any index on `configuration.value` | Tiny table, full scan is optimal |

---

## 6. Maintenance

| Concern | Practice |
| --- | --- |
| Bloat | Autovacuum tuned per table; `seat_occupancy` and `outbox` get aggressive settings because they are update-heavy |
| Index creation | `CREATE INDEX CONCURRENTLY` in production, always — no long exclusive locks (ADR-A06) |
| Index rebuild | `REINDEX CONCURRENTLY` when bloat exceeds threshold; never during peak |
| Statistics | `ALTER TABLE ... SET STATISTICS` raised on `seat_occupancy.service_id` and `booking.status`, where skew is likely |
| Unused indexes | Reviewed monthly via `pg_stat_user_indexes`; an index with zero scans for 30 days is a candidate for removal |
| Duplicate indexes | Prevented at review; IX-20/IX-21 is the only intentional overlap and is documented above |
| Monitoring | `pg_stat_statements` on; slow-query log at 200 ms; index hit ratio tracked per table |

**The rule that keeps this honest:** an index is removed when its query is
removed. Indexes accumulate silently otherwise, and a schema with 60 indexes on
35 tables is a schema nobody understands.

---

## 7. Growth and partitioning triggers

| Table | Expected growth | Trigger to act |
| --- | --- | --- |
| `booking_event` | One row per state transition | Partition by month when > 50 M rows |
| `audit_entry` | Every privileged action | Partition by month when > 50 M rows |
| `payment_event` | A handful per payment | Partition by month when > 20 M rows |
| `ledger_entry` | Several per booking | BRIN on `occurred_at` when > 100 M rows; consider partitioning |
| `outbox` | High churn, short retention | No partitioning; 90-day retention keeps it small |
| `seat_occupancy` | Grows with bookings | Archive `RELEASED`/`EXPIRED` older than 90 days to cold storage |
| `availability_mirror` | Fixed by service count | No action; upsert keeps it bounded |

These are thresholds to **review**, not automatic actions. Partitioning is a
one-way door in operational complexity and is deferred until the numbers justify
it — with the exception that `booking_event` and `audit_entry` are designed to be
partition-friendly from day one (monotonic keys, time column, no cross-partition
uniqueness).

---

## 8. Verification before release

| Check | Method |
| --- | --- |
| Every named query has an index | `EXPLAIN (ANALYZE, BUFFERS)` per query in §2, recorded in the test suite |
| No sequential scan on a hot path | Assert `Seq Scan` absent for Q-SEARCH, Q-AVAIL-*, Q-IPN-LOOKUP |
| Exclusion constraint uses IX-09 | `EXPLAIN` shows the GiST index, not a filter |
| Partial indexes are chosen | `EXPLAIN` on the sweeper shows the partial index, not the full one |
| Index write cost is acceptable | Benchmark booking creation with all indexes present |
| No unused index after 30 days of staging | `pg_stat_user_indexes.idx_scan = 0` review |

---

## 9. Open questions

| ID | Question | Effect |
| --- | --- | --- |
| Q-DB-07 | What is the expected booking volume at launch and in year one? | Partitioning thresholds in §7 are estimates until this is known |
| Q-DB-08 | Will operator reporting run against the primary or a replica? | If primary, IX-19 and IX-44 need review for reporting load |
| Q-DB-05 | Settlement report granularity | Determines whether Q-RECON-DAY is per-day or per-transaction |

---

## 10. Related documents

- [`DATABASE_SCHEMA.md`](DATABASE_SCHEMA.md) — tables and constraints
- [`DATABASE_RELATIONSHIPS.md`](DATABASE_RELATIONSHIPS.md) — join paths these indexes serve
- [`TRANSACTION_DESIGN.md`](TRANSACTION_DESIGN.md) — locking and concurrency
- [`../05-architecture/decisions/ADR-A02-postgresql-system-of-record.md`](../05-architecture/decisions/ADR-A02-postgresql-system-of-record.md)
