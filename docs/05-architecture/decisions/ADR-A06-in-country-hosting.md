# ADR-A06 — In-country hosting, single country, two sites

**Status:** Accepted — owner approval 2026-12-02; provider selection open (Q-15c)
**Date:** 2026-12-01
**Revised:** 2026-12-01 after Stage 2 residency analysis
**Scope:** Architecture

## Context

The team is assumed small (team size is open, Q-17), the pilot has low and
bursty traffic, and there is no cloud region in Bangladesh. Stage 2 established that the Personal Data Protection
Ordinance, 2025 classifies financial and identity data as confidential and
requires confidential personal data to be stored within Bangladesh
([`../../02-requirements/HOSTING_AND_RESIDENCY.md`](../../02-requirements/HOSTING_AND_RESIDENCY.md)),
and the owner approved that constraint as NFR-604 / CON-008.

The original version of this record assumed a single offshore region on a
managed platform. That assumption is not compatible with the approved
requirement and has been replaced.

## Decision

1. All application processing, primary PostgreSQL, ticket object storage and
   backups run **inside Bangladesh**.
2. A **global CDN** serves static assets and non-personal content only. No
   personal data is cached at the edge.
3. Telemetry may leave the country only after personal data is stripped at the
   source; traces carry identifiers, not personal data.
4. Disaster recovery uses a **second in-country site**, not another country.
5. One container image runs as two process types (API, worker) plus the web
   tier. Provisioning is by Terraform; deployments come from CI; migrations run
   as a gated pipeline step.
6. If no in-country managed platform meets the SLA, we operate the substrate
   ourselves (containers on IaaS, self-managed PostgreSQL with verified
   restores). This is accepted as a known capacity cost.

## Rationale

- Compliance is not negotiable; a cheaper offshore region is a liability, not a
  saving.
- In-country hosting is also **faster** for passengers than Singapore or Mumbai,
  so the compliance choice does not trade away performance.
- Stripping PII before telemetry leaves preserves observability without
  expanding the data footprint abroad.
- A second in-country site gives a real recovery target without multi-country
  replication.

## Alternatives considered

- **Offshore hyperscaler region (Singapore/Mumbai)** — rejected: conflicts with
  NFR-604 for confidential data. Reconsider only if legal advice reclassifies
  our data as internal.
- **Offshore plus encryption and contractual safeguards** — rejected for the
  same reason; encryption does not change where data is stored.
- **Multi-country active-active** — rejected: unnecessary for a pilot and
  directly contrary to the residency requirement.

## Consequences

- Managed-service convenience may be unavailable; patch management, PostgreSQL
  operations and backup verification become ours.
- Unit costs per compute hour may be higher than a hyperscaler; egress is
  cheaper.
- Latency improves, so the earlier 40–80 ms regional assumption is void.
- Provider capability is unverified (Q-15c). Acceptance covers the residency and
  two-site topology decision, not vendor selection; if no in-country option meets
  the SLA, the self-managed substrate in §6 applies.
- Any move of confidential data abroad requires a superseding ADR and a legal
  opinion.

## Related documents

- [`../../02-requirements/HOSTING_AND_RESIDENCY.md`](../../02-requirements/HOSTING_AND_RESIDENCY.md)
- [`../TECH_STACK.md`](../TECH_STACK.md)
- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
