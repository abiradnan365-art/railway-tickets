# ADR-A09 — Redis for ephemeral state only

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-02
**Scope:** Architecture

## Context

Four needs share a shape: they are small, hot, short-lived, and must be shared
across stateless API replicas.

- Server-side sessions (ADR-A04).
- Per-account and per-IP rate limits, including booking bursts.
- Idempotency keys for booking creation.
- Short-TTL availability snapshots (FR-205).

A distributed lock is also useful for scheduled jobs that must not run twice
concurrently. Each need could be solved separately — sessions in PostgreSQL,
limits in-process, snapshots in a table — but that is four mechanisms to operate
and four failure modes to reason about.

## Decision

1. Redis (or a compatible implementation such as Valkey) is used for ephemeral
   state: sessions, rate-limit counters, idempotency keys, availability
   snapshots and job locks.
2. Redis is **never** a system of record. Losing all Redis data must not lose a
   booking, a payment or a taka.
3. Failure behaviour is defined per use, not globally:

   | Use | If Redis is unavailable |
   | --- | --- |
   | Sessions | Fail closed — re-authenticate |
   | Rate limits | Degrade to conservative in-process limits |
   | Idempotency | Fall back to database unique constraints |
   | Availability snapshots | Miss and call the provider |
   | Job locks | Skip the run; the next schedule retries |

4. Availability snapshots expire in seconds, not minutes, and carry their age so
   the UI can label staleness (FR-205).
5. No personal data is written to Redis beyond the session identifier and the
   minimum needed for the session to function.

## Rationale

- One dependency, one operational skill, five needs met.
- Sub-millisecond reads keep the session check off the database hot path.
- Defining failure behaviour per use prevents the common mistake of treating a
  cache outage as a total outage.

## Alternatives considered

- **Memcached** — rejected: no persistence, no data structures, no locking
  primitive.
- **Database-backed sessions and limits** — rejected: adds write load to the
  primary for data that is disposable, and makes every request a database
  round trip.
- **In-process memory** — rejected: incompatible with multiple replicas and
  lost on every deploy.
- **Caching booking or payment state** — rejected outright: authoritative data
  belongs in PostgreSQL.

## Consequences

- A shared dependency on the request path; its failure mode must be tested, not
  assumed.
- Memory sizing becomes an operational concern during ticket-release peaks.
- If Redis is later replaced, the interface is narrow enough that the change is
  contained to the infrastructure adapters.

## Related documents

- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
- [`../TECH_STACK.md`](../TECH_STACK.md)
- [ADR-A04](ADR-A04-server-side-session-auth.md)
