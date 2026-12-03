# ADR-0004 — User role model: Passenger, Operator, Admin

**Status:** Accepted — owner decision, 2026-12-01
**Date:** 2026-12-01

## Context

ADR-0002 fixed the product as consumer-only and left the role model implicit,
listing "traveller, support/admin, system operator". The owner has now
specified the role set explicitly, so it is recorded as a decision rather than
inferred from the booking journeys.

## Decision

The system has exactly three user roles in the MVP:

| Role | Who they are |
| --- | --- |
| **Passenger** | The retail customer who searches, books, pays for and manages their own journey. |
| **Operator** | Staff who run the service day to day: journeys, schedules and inventory operations, and passenger-facing support. |
| **Admin** | Staff who administer the platform: users and roles, configuration, and oversight of operator activity. |

Permissions for each role are defined in Stage 2 — this ADR fixes the role set,
not the permission matrix.

## Rationale

- Three roles cover the three distinct trust levels: end customer, service
  operation, platform administration.
- It matches the consumer-only scope of ADR-0002 with no unused tiers.
- Naming is fixed now so requirements and the glossary do not drift between
  "traveller", "user", "agent" and "operator".

## Alternatives considered

- **Two roles (Passenger, Admin)** — rejected: daily service operation is
  materially different from platform administration, and collapsing them
  violates least privilege.
- **Four or more roles (Agent, Corporate booker, Finance)** — excluded by
  ADR-0002; would require a new ADR to reintroduce.
- **No explicit role model (implicit permissions)** — rejected: untestable
  acceptance criteria.

## Consequences

- Authorisation is role-based with three roles; no role inherits another by
  default.
- Operator and Admin are separated so that operational actions are auditable
  against an administrator.
- "Passenger" is the canonical term; "traveller" and "customer" are synonyms
  only in prose and must not appear as role names.
- Adding, splitting or merging roles requires a superseding ADR.

## Open questions

- **Q-14:** Does "Operator" mean our own service-operation staff, staff of the
  railway/provider, or both? The permission boundary with Admin depends on it.

## Related documents

- [`ADR-0002`](ADR-0002-consumer-only-single-route-pilot.md)
- [`../01-discovery/DISCOVERY.md`](../01-discovery/DISCOVERY.md)
