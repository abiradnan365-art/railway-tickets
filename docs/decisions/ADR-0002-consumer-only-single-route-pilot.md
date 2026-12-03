# ADR-0002 — Consumer-only product with a single-route MVP

**Status:** Accepted — owner decision, 2026-12-01
**Date:** 2026-12-01

## Context

Two owner decisions shape the product: who buys (B2C, B2B or both) and how much
must work before launch. Both affect the user-role model, permission model and
the size of the first release.

The owner selected consumer-only retail and a single-route pilot.

## Decision

1. Customers are individual travellers only. There are no agents, agencies or
   corporate bookers in the MVP.
2. The MVP proves one end-to-end journey on one origin–destination pair
   (route to be chosen — B-02).
3. Staff-facing capability is limited to what operating the pilot requires:
   support and administration of accounts and bookings.

## Rationale

- A single audience removes an entire permission tier from the MVP.
- One route proves search → selection → payment → ticket → cancellation without
  committing to national coverage.
- Scope is small enough that acceptance criteria can be made measurable.

## Alternatives considered

- **B2B/agency first** — rejected: requires credit terms, settlement and
  multi-user accounts before any booking flow exists.
- **Full national network at launch** — rejected: compliance and integration
  load is disproportionate to a pilot.
- **Both B2C and B2B** — rejected for the MVP; remains a plausible later
  expansion requiring a new ADR.

## Consequences

- The role model is fixed at three roles — Passenger, Operator, Admin — see
  [ADR-0004](ADR-0004-user-role-model.md).
- Refunds, changes and cancellations are consumer journeys, not agent
  workflows.
- Aggregate reporting, credit limits and agent settlement are excluded.
- Expanding to B2B later requires revisiting the permission model.

## Related documents

- [`../01-discovery/DISCOVERY.md`](../01-discovery/DISCOVERY.md)
