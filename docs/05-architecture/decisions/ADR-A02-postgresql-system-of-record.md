# ADR-A02 — PostgreSQL as the system of record

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-01
**Scope:** Architecture

## Context

The domain is transactional: seats are held, money moves, bookings transition
through states, and duplicate or out-of-order events must be survivable.
Provider payloads vary and must be retained verbatim for dispute handling.

## Decision

PostgreSQL is the sole system of record. Money is stored as integer minor units
in BDT. Booking and payment state changes are guarded by transactions and
optimistic version checks. Provider payloads are retained in `JSONB` columns.
Redis holds only ephemeral or derived state.

## Rationale

- Foreign keys, uniqueness and check constraints enforce invariants the
  business depends on.
- `SELECT … FOR UPDATE` and unique indexes make idempotent handlers simple.
- `JSONB` keeps raw provider payloads queryable without schema churn.
- Partitioning by travel date is available when volume demands it.

## Alternatives considered

- **Document database** — rejected: weak multi-document transactions and no
  natural place for the constraints that prevent double-booking.
- **MySQL** — viable, but PostgreSQL's richer constraint, JSON and queueing
  features are preferable with no compensating advantage.
- **Redis as primary store** — rejected: not a durable system of record.

## Consequences

- Vertical scaling first; read replicas only for read-heavy paths.
- Migrations are forward-only, reviewed and transactional.
- Reporting and analytics read from replicas, never from the primary.

## Related documents

- [`../TECH_STACK.md`](../TECH_STACK.md)
