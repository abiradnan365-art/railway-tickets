# ADR-A01 — Modular monolith, not microservices

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-01
**Scope:** Architecture

## Context

The MVP is a single-route consumer product with one distributor, an unknown
contracting timeline (B-01) and a small team. Booking, payment and ticketing
must stay consistent with each other, and no independent scaling pressure has
been measured.

## Decision

Build one deployable API with strictly enforced internal modules, plus a
separate worker process from the same codebase. Modules expose interfaces and
own their tables; cross-module access to another module's tables is forbidden
and checked by tooling.

## Rationale

- Multi-row atomicity across booking and payment stays inside one database
  transaction.
- A single deployment keeps operational cost within the team's capacity.
- Module boundaries preserve the option of extraction if a constraint appears.
- The worker split already isolates the async workload that would otherwise
  justify a second service.

## Alternatives considered

- **Microservices** — rejected: distributed transactions, duplicated
  infrastructure and versioned contracts for no measured benefit at pilot size.
- **Unstructured monolith** — rejected: no boundary enforcement makes later
  extraction and testing impractical.

## Consequences

- One failure domain; a bug can take down all endpoints.
- Module contracts must be reviewed at code-review time.
- Extraction requires a superseding ADR and evidence of a real constraint.

## Related documents

- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
