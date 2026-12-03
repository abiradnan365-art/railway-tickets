# ADR-0003 — Railway integration posture is a contracted distributor, behind a provider port

**Status:** Proposed (conditional — blocked by B-01)
**Date:** 2026-12-01

## Context

The system must obtain train schedules, seat availability, fares and confirmed
bookings from a railway source. Options range from a contracted aggregator to
per-operator direct integration to an internal simulation.

The owner selected an aggregator/distributor API. Discovery found no public
evidence that an authorised third-party distribution channel exists for
Bangladesh Railway: ticketing is centralised in CCSRTS and BR publicly
disclaims liability for third-party sales, treating social-media resale as
black-marketing (DISCOVERY F-01 to F-03).

## Decision

Two parts, deliberately separated:

1. **Target:** integrate through an entity contractually authorised to
   distribute Bangladesh Railway inventory. Direct per-carrier integration is
   the fallback if no distributor can be contracted.
2. **Design constraint:** all integration sits behind a provider port
   (anti-corruption layer). No domain code may depend on a specific provider's
   model, identifiers or error semantics.

Until an agreement exists, development runs against a simulated provider
implementing the same port.

## Rationale

- The owner's preferred commercial route is preserved.
- A provider port keeps the core booking domain independent of a supplier we
  cannot yet name, and makes the simulation a first-class citizen rather than
  throwaway scaffolding.
- Separating "what we target" from "how we isolate it" means B-01 can resolve
  without forcing rework.

## Alternatives considered

- **Direct BR integration only** — retained as fallback; not chosen as target
  because onboarding is slower and less likely for a pilot.
- **Screen-scraping or automating the public portal** — rejected: conflicts
  with BR's stated channel policy, creates legal exposure, and is brittle.
- **Commit to a named provider now** — rejected: no provider can be named
  without inventing a fact.

## Consequences

- Integration is not a Stage 2 blocker for requirements, only for final
  acceptance against real inventory.
- A simulated provider must be specified and maintained.
- The distributor agreement becomes a project dependency tracked as B-01.
- Provider-specific constraints (identity checks, refund rules, quotas) are
  recorded as assumptions until contract terms exist.

## Related documents

- [`../01-discovery/DISCOVERY.md`](../01-discovery/DISCOVERY.md)
