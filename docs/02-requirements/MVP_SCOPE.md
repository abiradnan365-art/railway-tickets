# MVP Scope

**Status:** Approved — 2026-12-01
**Stage:** 2
**Date:** 2026-12-01

---

## 1. MVP definition

A single-route, consumer-only booking service for Bangladesh Railway journeys:
a passenger registers, searches the pilot route, holds seats, pays through a
licensed payment provider, receives a ticket, and can cancel and be refunded —
while Operators support bookings and Admins manage roles and see an audit trail.

Everything outside that sentence is excluded below, regardless of how small it
looks.

## 2. MoSCoW prioritisation

### Must — MVP cannot ship without these

| Capability | Requirements |
| --- | --- |
| Account registration with OTP verification | FR-101, FR-102 |
| Sign in / sign out, server-side sessions | FR-103, FR-105 |
| Password reset | FR-104 |
| Three-role authorisation enforced at the API | FR-107, FR-110 |
| TOTP for Operator and Admin | FR-108 |
| Sign-in throttling and lockout | FR-109 |
| Journey search on the pilot route | FR-201, FR-202, FR-203, FR-207 |
| Distinct no-results and provider-down states | FR-204, FR-205 |
| Seat hold and booking creation | FR-301, FR-303, FR-304 |
| Idempotent booking creation | FR-306 |
| Booking summary and confirmation reference | FR-305, FR-307 |
| My bookings | FR-308 |
| Booking event history | FR-309 |
| Cancellation with eligibility shown first | FR-311, FR-312 |
| Payment via hosted provider surface | FR-401 to FR-405 |
| Verified, replay-safe callbacks | FR-403, FR-404 |
| Automatic refund on fulfilment failure | FR-406 |
| Refund on cancellation, with visible status | FR-407, FR-408 |
| Ticket issuance and delivery | FR-501 to FR-504 |
| Transactional notifications with durable outbox | FR-601 to FR-603 |
| Operator booking lookup and detail | FR-701, FR-702 |
| Operator retry of failed fulfilment | FR-703 |
| Operator cannot change fares, bookings or roles | FR-706, FR-707 |
| Admin role and account management | FR-801, FR-802 |
| Audit log and immutable entries | FR-804 to FR-806 |
| Consent capture, export and deletion requests | FR-901 to FR-904 |
| Health endpoints and audit of financial actions | FR-905, FR-906 |
| Security, performance, availability and privacy NFRs | NFR-101 … NFR-906 |

### Should — expected, may slip one release with approval

FR-106 profile editing · FR-206 journey detail · FR-310 duplicate-booking
prevention · FR-409 receipt · FR-410 reconciliation view · FR-505 ticket
re-send · FR-506 re-issuance · FR-604 notification failure visibility ·
FR-704 catalogue refresh · FR-705 support notes · FR-803 configuration ·
FR-907 breach workflow · NFR-905 coverage target.

### Could — deliberate later

Saved traveller profiles · seat preference · result filtering and sorting ·
Bangla interface · Apple/Google wallet passes · waiting-room experience ·
push notifications · saved payment instruments (tokenised at the provider) ·
operator performance dashboards.

### Won't — explicitly excluded from this release

Guest checkout (FR-313) · B2B/agency · additional routes · multi-country ·
native mobile apps · loyalty or referral · dynamic pricing · assisted or
walk-up booking (FR-908) · marketing messaging (FR-605) · stored card data
(FR-411) · multi-currency (FR-412) · partial refunds · group/party bookings ·
waitlist or "notify me".

## 3. Exclusions and rationale

| Excluded | Why |
| --- | --- |
| Guest checkout | Removes the account and consent anchor the privacy model relies on |
| B2B/agency | Excluded by ADR-0002; adds settlement and permission tiers |
| Additional routes | D-04; the pilot must prove one route first |
| Native apps | A-01; unconfirmed, and doubles client surface |
| Loyalty, marketing | Out of scope for a pilot; adds consent complexity |
| Partial refunds | Requires item-level provider semantics we do not have |
| Stored payment instruments | Expands PCI and privacy scope for marginal benefit |

## 4. Release criteria

The MVP is releasable only when **all** of the following hold:

1. Every **Must** requirement passes its acceptance criteria in staging.
2. The booking journey passes end to end against the simulated provider, and
   against the real provider if B-01 is resolved.
3. Duplicate and replayed payment callbacks produce no double state change
   (demonstrated, not asserted).
4. A seat can be proven to belong to at most one confirmed booking under
   concurrent attempts (NFR-401).
5. No critical or high vulnerability is open in dependency or application
   scanning (NFR-105).
6. WCAG 2.2 AA checks pass on the passenger journey (NFR-701).
7. Performance targets in NFR-201 to NFR-205 are met on staging.
8. Consent capture, export and deletion are demonstrated (NFR-601, FR-902/903).
9. Hosting complies with the residency decision (NFR-604, Q-15).
10. A distributor agreement exists, or the release is explicitly labelled
    **non-commercial** and cannot take real payments.

Criterion 10 is a hard gate: taking money for tickets the system cannot fulfil
is not a releasable state.

## 5. Phasing

| Phase | Content | Gate |
| --- | --- | --- |
| **P0 — Foundation** | Repo, CI, environments, simulated provider, migrations, auth | Architecture approved |
| **P1 — Booking core** | Search, hold, booking, payment, ticket, notifications | Simulated provider passing end-to-end |
| **P2 — Trust and operations** | Operator tooling, admin, audit, privacy flows | Security and privacy review |
| **P3 — Pilot** | One route, real provider, monitored launch | B-01 resolved; all release criteria met |
| **P4 — Post-pilot** | Additional routes, Bangla, native app decision | Pilot data and owner approval |

## 6. Dependency gates

| Dependency | Blocks | Workaround while open |
| --- | --- | --- |
| B-01 distributor | Real inventory, real fulfilment, go-live | Simulated provider; all domain work proceeds |
| Q-07 gateway contract | Live payment collection | **Resolved** — SSLCOMMERZ (ADR-A07); merchant agreement pending |
| Q-08 refund model | **Resolved** — accepted 2026-12-01; provider values remain configuration | — |
| Q-15 residency | Hosting choice | Design assumes in-country primary (see HOSTING_AND_RESIDENCY.md) |
| Q-14 Operator scope | Permission matrix | Conservative: Operator has no configuration rights |

## 7. Definition of done

A requirement is done when: code is reviewed, automated tests cover the
acceptance criteria, the NFR it touches is measured, documentation and the
traceability table are updated, and it is demonstrable in staging.

## 8. Change control

Adding a **Won't** item to this release requires an owner decision recorded as
an ADR. Moving a **Must** to a later release requires the same. Scope does not
change by implication.
