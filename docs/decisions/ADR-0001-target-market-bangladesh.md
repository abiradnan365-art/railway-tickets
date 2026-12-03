# ADR-0001 — Target market is Bangladesh

**Status:** Accepted — owner decision, 2026-12-01
**Date:** 2026-12-01

## Context

Market was undecided at project setup (Q-01). Market choice determines the
regulator, currency, language, available railway data sources and payment
landscape, so no requirement or architecture work can be finalised without it.

The owner selected Bangladesh, with Taka (BDT) as currency and English as the
initial product language.

## Decision

1. The product targets Bangladesh only for the MVP and near-term roadmap.
2. All monetary values are handled in BDT.
3. The MVP user interface is English; Bangla is a candidate future addition.

## Rationale

- A single national market keeps regulatory scope, payment scope and
  integration scope bounded for a pilot.
- Bangladesh Railway is the sole national rail operator, so the integration
  surface is a single provider rather than a multi-carrier marketplace.
- English was chosen by the owner as the launch language.

## Alternatives considered

- **Multi-country / regional launch** — rejected: multiplies regulatory and
  integration effort before a single booking flow is proven.
- **Bangla-first UI** — not rejected on merit; deferred, and left open as Q-09.

## Consequences

- Personal Data Protection Ordinance, 2025 applies (see DISCOVERY F-04).
- Payment scope is limited to instruments available in Bangladesh.
- Localisation infrastructure is still needed, because Bangla is likely
  required later; the decision defers, but does not remove, that work.
- Any expansion outside Bangladesh requires a new ADR.

## Related documents

- [`../01-discovery/DISCOVERY.md`](../01-discovery/DISCOVERY.md)
