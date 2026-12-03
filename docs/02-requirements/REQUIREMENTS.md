# Requirements Baseline — Railway Ticket Booking System

**Status:** Approved — 2026-12-01
**Stage:** 2
**Date:** 2026-12-01

---

## 0. Approval record

Approved by the project owner on 2026-12-01 ("accepted").

Scope of the approval, stated explicitly so nothing is assumed:

| What was approved | Effect |
| --- | --- |
| Every requirement classified `P` at drafting time | Promoted to `C` (confirmed) — 60 functional requirements |
| Business rules BR-001 … BR-007 | Confirmed as baseline |
| MVP scope, MoSCoW and release criteria | Confirmed |
| Refund responsibility model (PAYMENT_MODEL §6) | Confirmed as our operating model; provider-specific values remain configuration |
| Payment direction: aggregator PSP + merchant of record | Confirmed as **direction**; provider selection (Q-07a) still open |
| Concurrency targets NFR-501 … NFR-505 | Confirmed as MVP and 12-month targets |

**Not** covered by this approval: the architecture ADRs (A01–A06) remain
`Proposed` pending your separate review; Q-18 (primary stack experience) is
unanswered; and every `U` item below is still unresolved.

> **Update 2026-12-02:** architecture ADRs A01–A10 were approved at Stage 5.
> Q-18 and every `U` item in this table remain unresolved.

### Amendments after approval

| Date | Change | Cause |
| --- | --- | --- |
| 2026-12-01 | FR-403 changed from *signed callbacks* to *out-of-band validation*; FR-411 extended to cover card fields in validation responses | Gateway selected (D-07, ADR-A07): IPNs are unsigned |
| 2026-12-01 | CON-010 (sole gateway) and CON-011 (fixed registered egress IP) added; EI-02 status set | Same |
| 2026-12-02 | **A1** — FR-407 extended with refund idempotency | Conformance audit AUD-06: duplicate-refund risk; US-11 already asserted it |
| 2026-12-02 | **A2** — NFR-205 split into acknowledgement and application targets | AUD-05: "fully processed" was untestable under the asynchronous IPN design |
| 2026-12-02 | **A3** — NFR-604 scope defined to include backups, ticket artefacts and derived stores | AUD-10: "stored" was undefined; log/trace scope left to Q-15a |
| 2026-12-02 | **A4** — NFR-109 added: provider credentials never logged | AUD-09: control existed only in ADR-A07 and architecture prose |
| 2026-12-02 | **A5** — FR-314 added: scheduled reconciliation and orphan resolution (Must) | AUD-07: the two-phase booking window had no requirement behind it |
| 2026-12-02 | **A6** — NFR-206 added: catalogue staleness bound | AUD-08: sync state and sync job had no requirement |
| 2026-12-02 | **A7** — FR-807 retired; FR-411 restates it | AUD-11: tautological requirement that could never fail a test |

Requirement text changes after approval are listed here rather than made
silently.

## 1. How to read this document

Every requirement carries an ID, a MoSCoW priority and a status:

| Status | Meaning |
| --- | --- |
| **C — Confirmed** | Approved by the owner on 2026-12-01, or traceable to an approved decision (D-01 … D-06). |
| **P — Proposed** | Written but not approved. None outstanding after the 2026-12-01 approval. |
| **U — Unresolved** | Cannot be finalised until a named open question is answered. |
| **R — Retired** | Withdrawn after approval; the row is kept so the ID is never reused. |

A requirement being `C` means its **text** is agreed. It does not mean the
external dependency behind it is resolved — dependencies are tracked separately
in §9.

Current size after the 2026-12-02 amendments: **76 functional requirements
(75 active, 1 retired)** and **50 non-functional requirements**.

Rules applied while writing this baseline:

- Nothing inferred from an assumption is written as a confirmed requirement.
- Where a fact is unknown, the requirement states the **behavioural need** and
  the unknown is carried in the open-questions register.
- Commercial dependencies (B-01) do not block requirements; they block
  acceptance and go-live.

Requirement IDs are stable and never reused.

## 2. Actors

| Actor | Type | Basis |
| --- | --- | --- |
| **Passenger** | Human, external | D-06 |
| **Operator** | Human, internal | D-06 |
| **Admin** | Human, internal | D-06 |
| **System** | Non-human (worker, scheduler) | ADR-A01 |
| **Railway distributor** | External system | ADR-0003 |
| **Payment provider** | External system | ADR-A05 |

Role membership is fixed (D-06). What each role may do is defined below by
requirement, not assumed from the role name — **Q-14 remains open**.

## 3. Functional requirements

### 3.1 Identity and access

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-101 | A passenger can self-register using a mobile number or email address as the account identifier. | Must | C |
| FR-102 | Registration is completed only after OTP verification of the chosen identifier. | Must | C |
| FR-103 | A user can sign in and sign out; sign-out revokes the session server-side. | Must | C |
| FR-104 | A user can reset a forgotten password through a verified channel. | Must | C |
| FR-105 | Sessions expire after a configurable idle period and on privilege change. | Must | C |
| FR-106 | A passenger can view and update their profile and contact details. | Should | C |
| FR-107 | Every API request is authorised against the caller's role. | Must | C |
| FR-108 | Operator and Admin sign-in additionally requires TOTP multi-factor authentication. | Must | C |
| FR-109 | Repeated failed sign-in attempts are throttled and lock the account temporarily. | Must | C |
| FR-110 | A passenger cannot invoke Operator or Admin capabilities by any route, including direct API calls. | Must | C |

### 3.2 Search and discovery

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-201 | A passenger can search journeys by origin station, destination station and travel date. | Must | C |
| FR-202 | Results show, per journey: train identity, departure and arrival times, duration, travel class, fare and current availability. | Must | C |
| FR-203 | Fares are displayed in BDT with any separate charges itemised. | Must | C |
| FR-204 | The system distinguishes "no journeys exist" from "provider unavailable" and never presents one as the other. | Must | C |
| FR-205 | Availability shown to a passenger is no older than the configured snapshot TTL. | Must | C |
| FR-206 | A passenger can open a journey detail view before booking. | Should | C |
| FR-207 | Search is restricted to the pilot route (D-04). | Must | C |

### 3.3 Booking

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-301 | A passenger selects a journey, travel class, number of passengers and, where the provider exposes it, specific seats. | Must | C |
| FR-302 | A passenger supplies the details required for each traveller; the required field set is provider-defined (Q-10). | Must | U |
| FR-303 | Creating a booking places a seat hold with the provider and records the hold reference and expiry. | Must | C |
| FR-304 | An unpaid hold expires automatically and the seats are released. | Must | C |
| FR-305 | A passenger reviews a summary of journey, passengers and total payable before payment. | Must | C |
| FR-306 | Booking creation is idempotent: repeating the same request never creates a second booking. | Must | C |
| FR-307 | A confirmed booking returns a reference the passenger can use to retrieve it. | Must | C |
| FR-308 | A passenger can list and open their own bookings, including historical ones. | Must | C |
| FR-309 | Every booking state transition is recorded with timestamp and cause. | Must | C |
| FR-310 | The system prevents two active bookings for the same traveller on the same journey. | Should | C |
| FR-311 | A passenger can request cancellation of an eligible booking. | Must | C |
| FR-312 | Cancellation eligibility and charges are presented before the passenger confirms. | Must | U |
| FR-313 | Guest checkout without an account is not offered in the MVP. | Won't | C |
| FR-314 | The system reconciles its booking and hold state against the provider on a schedule and resolves orphaned bookings without manual intervention, recording each resolution in the audit log. | Must | C |

### 3.4 Payment

Gateway: **SSLCOMMERZ** (ADR-A07). Requirements stay provider-neutral by sitting
behind the payment port; only FR-403's verification mechanism is shaped by the
gateway's unsigned IPN, and that amendment is recorded below the table.

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-401 | The system displays the payment instruments currently enabled. | Must | C |
| FR-402 | Payment is initiated through the payment port and completed on the provider's hosted surface. | Must | C |
| FR-403 | The system treats a provider callback as a hint only and verifies it against the provider's validation API before any state change; unverifiable, amount-mismatched or replayed callbacks are rejected. | Must | C |
| FR-404 | Payment outcomes are recorded idempotently; a duplicated callback cannot double-apply an outcome. | Must | C |
| FR-405 | A failed or abandoned payment releases the hold or leaves it to expire, and the booking reflects the true state. | Must | C |
| FR-406 | If payment succeeds but fulfilment fails, the passenger is refunded automatically without manual intervention. | Must | C |
| FR-407 | Cancellation refunds are issued through the payment port and recorded in the ledger. A repeated refund request for the same booking and reason returns the existing refund and never creates a second one. | Must | C |
| FR-408 | A passenger can see the status of each refund against their booking. | Must | C |
| FR-409 | A receipt is issued for every successful payment. | Should | C |
| FR-410 | A reconciliation view compares our ledger with the provider's settlement report. | Should | C |
| FR-411 | The system never stores card numbers, CVV or full track data, including card fields returned by a provider validation response. | Must | C |
| FR-412 | Multi-currency payment is not supported; BDT only. | Won't | C |

**Amendment 2026-12-01 (owner decision: SSLCOMMERZ).** FR-403 previously required
*signed* callbacks. SSLCOMMERZ sends an unsigned IPN, so the requirement now
requires out-of-band verification instead. Security strength is unchanged — a
server-to-server validation call plus amount comparison is stronger evidence
than an unsigned body — but the wording would have specified an unimplementable
mechanism. Recorded here rather than silently rewritten.

### 3.5 Ticketing

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-501 | A ticket is issued only after the booking reaches `CONFIRMED`. | Must | C |
| FR-502 | The ticket is delivered by email and by an SMS link. | Must | C |
| FR-503 | A passenger can view and download their ticket at any time. | Must | C |
| FR-504 | The ticket carries the journey, passenger, booking reference and a scannable code. | Must | C |
| FR-505 | A passenger can request a ticket re-send. | Should | C |
| FR-506 | Re-issuance after a provider change produces a new document and invalidates the old one. | Should | C |

### 3.6 Notifications

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-601 | Transactional email is sent for verification, confirmation and cancellation. | Must | C |
| FR-602 | SMS is used for OTP delivery and ticket links. | Must | C |
| FR-603 | Notifications are dispatched through a durable outbox with bounded retries. | Must | C |
| FR-604 | A failed notification is visible to Operators and can be retried. | Should | C |
| FR-605 | Marketing messaging is out of scope; only service messages are sent. | Won't | C |

### 3.7 Operator capabilities

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-701 | An Operator can look up a booking by reference, mobile number or email. | Must | C |
| FR-702 | An Operator can view a booking's passengers, payment state, ticket state and event history. | Must | C |
| FR-703 | An Operator can retry a failed fulfilment or notification. | Must | C |
| FR-704 | An Operator can trigger a refresh of the catalogue and availability mirror. | Should | C |
| FR-705 | An Operator can attach an internal support note to a booking. | Should | C |
| FR-706 | An Operator cannot assign roles or change system configuration. | Must | C |
| FR-707 | An Operator cannot alter fares, availability or confirmed bookings. | Must | C |

### 3.8 Administration

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-801 | An Admin can create, disable and re-enable Operator and Admin accounts. | Must | C |
| FR-802 | An Admin can assign and revoke roles. | Must | C |
| FR-803 | An Admin can view and change non-secret configuration and feature flags. | Should | C |
| FR-804 | An Admin can search the audit log by actor, action and time range. | Must | C |
| FR-805 | Every privilege or configuration change writes an audit entry. | Must | C |
| FR-806 | An Admin cannot delete audit entries. | Must | C |
| FR-807 | *(Retired 2026-12-02 — restated by FR-411; no separate control exists. ID not reused.)* | — | R |

### 3.9 Platform and compliance

| ID | Requirement | Priority | Status |
| --- | --- | --- | --- |
| FR-901 | Consent is captured before processing and is versioned, timestamped and revocable. | Must | C |
| FR-902 | A data subject can request an export of their personal data in a readable format. | Must | C |
| FR-903 | A data subject can request deletion; data under a legal retention obligation is retained and disclosed as such. | Must | C |
| FR-904 | Retention rules are enforced by scheduled jobs, not by manual action. | Must | C |
| FR-905 | Health and readiness endpoints exist for every deployable process. | Must | C |
| FR-906 | All financial and privileged actions are written to an append-only audit log. | Must | C |
| FR-907 | The system supports investigating and reporting a personal-data breach. | Should | C |
| FR-908 | Walk-up or assisted booking by an Operator is not offered in the MVP. | Won't | C |

## 4. Non-functional requirements

Targets are measurable and testable. All are **C** unless marked otherwise.

### 4.1 Security

| ID | Requirement |
| --- | --- |
| NFR-101 | All traffic uses TLS 1.2 or higher; HSTS is enabled on public hosts. |
| NFR-102 | Passwords are hashed with Argon2id using current recommended parameters. |
| NFR-103 | The system holds no cardholder data; payment surfaces are provider-hosted (PCI SAQ-A scope). |
| NFR-104 | Secrets live in a managed secret store, are never committed, and rotate on a defined schedule. |
| NFR-105 | A release is blocked if dependency scanning finds a known critical vulnerability. |
| NFR-106 | The application targets OWASP ASVS Level 2 for the passenger and staff journeys. |
| NFR-107 | Authentication, search and booking endpoints are rate-limited per account and per source. |
| NFR-108 | Application database accounts hold only the privileges each module needs. |
| NFR-109 | Payment provider credentials and secrets are never written to logs, traces, error reports or support tooling; outbound request URLs are redacted before any diagnostic capture. |

### 4.2 Performance

| ID | Requirement |
| --- | --- |
| NFR-201 | Journey search responds at p95 ≤ 800 ms server-side, excluding provider time. |
| NFR-202 | Booking creation responds at p95 ≤ 1.2 s excluding provider time. |
| NFR-203 | Largest Contentful Paint ≤ 2.5 s at p75 on a mid-range mobile device over 4G. |
| NFR-204 | Initial JavaScript for the booking route is ≤ 200 KB compressed. |
| NFR-205 | An IPN is acknowledged within 500 ms p95; a verified payment outcome is applied to the booking within 5 s p95 of the validation response. |
| NFR-206 | Catalogue data — stations, trains, schedules, coaches and fares — is no older than the configured sync interval, and its staleness is exposed as a health signal. |

### 4.3 Availability and resilience

| ID | Requirement |
| --- | --- |
| NFR-301 | Booking creation is available 99.5% per calendar month. |
| NFR-302 | When the provider is unavailable, read paths degrade to a clear message and booking creation fails closed. |
| NFR-303 | RTO ≤ 4 hours. RPO = 0 for ledger entries and payment records, achieved by synchronous commit to an in-country standby; RPO ≤ 5 minutes for all other data. |
| NFR-304 | No single instance restart loses an accepted booking or in-flight payment notification. |

### 4.4 Data integrity

| ID | Requirement |
| --- | --- |
| NFR-401 | A seat can belong to at most one confirmed booking; the database enforces this. |
| NFR-402 | Duplicate or out-of-order external events produce the same final state as a single correct event. |
| NFR-403 | The payment ledger reconciles to the provider settlement report with zero unexplained differences. |
| NFR-404 | Booking state transitions are enforced by a state machine; invalid transitions are rejected. |
| NFR-405 | Money is stored as integer minor units in BDT; floating point is never used. |

### 4.5 Scalability (answers Q-16)

| ID | Requirement |
| --- | --- |
| NFR-501 | **MVP:** sustain 100 concurrent active sessions, 5 booking creations/s sustained and 20/s for a 60 s burst, and 100 cached search requests/s. |
| NFR-502 | **MVP:** sustain 500 OTP SMS per minute without queuing beyond 30 s. |
| NFR-503 | **12-month target:** 1,000 concurrent sessions, 25 booking creations/s, 500 search requests/s. |
| NFR-504 | **Peak release:** 5,000 sessions waiting in a controlled admission queue with no error page and no data loss. |
| NFR-505 | API and web tiers scale horizontally; no request is bound to a specific instance. |

Rationale: one route has a bounded daily seat inventory. At 5 bookings/s for a
minute the system must absorb ~300 bookings — an order of magnitude above the
seats a single route can release — so the MVP target covers a realistic
release spike with headroom. Exact route capacity is Q-21.

### 4.6 Privacy and compliance (PDPO 2025)

| ID | Requirement |
| --- | --- |
| NFR-601 | Personal data is collected only for stated purposes, with consent recorded before non-contractual processing. |
| NFR-602 | Data minimisation is applied to every field collected at checkout. |
| NFR-603 | Personal data is encrypted at rest and in transit; identifiers are pseudonymised where feasible. |
| NFR-604 | Confidential and restricted personal data is stored within Bangladesh. Storage includes primary data, backups, ticket artefacts and any derived store containing personal data; logs and traces containing personal data are covered subject to Q-15a. **[U — pending legal confirmation of classification]** |
| NFR-605 | A personal-data breach assessed as harmful is notified to the Authority within the statutory window. |
| NFR-606 | Data-subject requests are fulfilled within the statutory window once defined. |
| NFR-607 | Processing records are retained at least 5 years; personal data is retained no longer than its purpose requires. |
| NFR-608 | Data processing activities are logged sufficiently to evidence compliance. |

> **Precautionary commitment (2026-12-02).** NFR-604 remains `U` until the
> operative Ordinance text confirms the classification (Q-11, Q-15a). The status
> reflects legal uncertainty, not intent: the approved architecture (ADR-A06)
> stores primary data, backups and ticket artefacts in-country regardless.

### 4.7 Accessibility, usability and compatibility

| ID | Requirement |
| --- | --- |
| NFR-701 | The passenger journey meets WCAG 2.2 AA. |
| NFR-702 | The full booking journey is operable by keyboard alone. |
| NFR-703 | The passenger journey is tested with at least one screen reader. |
| NFR-704 | The interface is usable from 360 px width upward. |
| NFR-705 | The last two major versions of Chrome, Safari, Firefox and Samsung Internet are supported on mobile. |
| NFR-706 | English is the MVP interface language; all strings are externalised for later Bangla localisation. **[C]** |
| NFR-707 | Times are stored in UTC and displayed in Asia/Dhaka. |

### 4.8 Observability and maintainability

| ID | Requirement |
| --- | --- |
| NFR-901 | Logs are structured and carry a correlation ID and, where applicable, a booking ID. |
| NFR-902 | The booking path is traceable end to end across web, API, worker and provider calls. |
| NFR-903 | RED metrics exist for every endpoint; USE metrics for every managed dependency. |
| NFR-904 | Alerts fire on booking failure rate, payment-ledger mismatch and outbox backlog. |
| NFR-905 | Domain modules maintain ≥ 80% line coverage; critical journeys have end-to-end tests. |
| NFR-906 | Deployments are zero-downtime and reversible by image tag. |

## 5. Business rules

All are **C**. The "Depends on" column is still binding: where a rule relies on
a provider input, the rule's text stands but its parameters are configuration to
be validated when the dependency resolves.

| ID | Rule | Depends on |
| --- | --- | --- |
| BR-001 | One passenger account per verified mobile number or email address. | — |
| BR-002 | A seat hold expires after a configured interval; the interval is provider-defined where the provider imposes one. | Q-04 |
| BR-003 | A booking is cancellable only while the provider permits it; our UI reflects, never overrides, provider eligibility. | Q-08 |
| BR-004 | Refunds are returned to the original instrument. | Q-07 |
| BR-005 | Fares are shown inclusive of the provider fare; any service fee is itemised separately. | Q-19 |
| BR-006 | A passenger may hold at most one active booking per journey. | — |
| BR-007 | No booking is created without a verified account. | — |

## 6. Constraints

| ID | Constraint | Basis |
| --- | --- | --- |
| CON-001 | Single national market: Bangladesh. | D-01 |
| CON-002 | Single currency: BDT, integer minor units. | D-01 |
| CON-003 | MVP interface language: English, externalised for localisation. | D-01 |
| CON-004 | MVP operates one pilot route only. | D-04 |
| CON-005 | Exactly three roles: Passenger, Operator, Admin. | D-06 |
| CON-006 | Integration only through the inventory/fulfilment port; no direct provider coupling in domain code. | ADR-A05 |
| CON-007 | No cardholder data is stored or transmitted through our systems. | ADR-A05 |
| CON-008 | Confidential and restricted personal data must remain in Bangladesh. | PDPO (pending legal) |
| CON-009 | Distribution requires an authorised channel; this is not yet established. | B-01 |
| CON-010 | SSLCOMMERZ is the sole payment gateway for the MVP. | Owner decision 2026-12-01 (ADR-A07) |
| CON-011 | Production egress uses a fixed public IP registered with the gateway. | SSLCOMMERZ live API requirement |

## 7. External interfaces

| ID | Interface | Direction | Status |
| --- | --- | --- | --- |
| EI-01 | Inventory and fulfilment (search, fare, hold, book, cancel) | Outbound + webhook | Uncontracted (B-01) |
| EI-02 | Payment (initiate, callback, validation, refund, refund status, settlement report) | Outbound + IPN | **Selected — SSLCOMMERZ (ADR-A07)**; merchant agreement pending |
| EI-03 | SMS (OTP, ticket link) | Outbound | Undetermined |
| EI-04 | Email (transactional) | Outbound | Undetermined |

## 8. Assumptions

| ID | Assumption | If false |
| --- | --- | --- |
| A-01 | Responsive web is the MVP client. | Additional client and auth surface |
| A-02 | One route means one origin–destination pair. | Narrower scope, faster MVP |
| A-03 | We are the merchant of record for the passenger payment. | Custody and licensing model changes (Q-19) |
| A-04 | The provider exposes seat-level selection. | Class-level selection only (Q-20) |
| A-05 | Provider holds seats on our behalf for a bounded interval. | Booking flow needs redesign |
| A-06 | Operator is our own service staff. | Permission boundary with Admin changes (Q-14) |

## 9. Dependencies and stage impact

| Dependency | Affected requirements | Impact if unresolved | Status |
| --- | --- | --- | --- |
| **B-01** distributor agreement | EI-01, FR-303/304, FR-406/407, BR-002/003; release criteria | Build proceeds on a simulated provider; **go-live blocked** | Open — critical |
| **Q-07** payment gateway | FR-401 to FR-410, NFR-103, BR-004 | Merchant agreement not signed; fees, settlement cycle and refund SLA unknown | **Resolved — SSLCOMMERZ (ADR-A07)**; contract open |
| **Q-08** refund responsibility | FR-311/312/407/408, BR-003 | — | Resolved 2026-12-01 |
| **Q-15** hosting/residency | NFR-604, ADR-A06 | Non-compliant hosting risk | Analysed; legal confirmation pending |
| **Q-14** Operator scope | FR-706/707, FR-801 | Permission matrix may need revision | Open |
| **Q-19** merchant of record | A-03, BR-005, FR-409 | Commercial and licensing model unclear | Open |
| **Q-22** SMS/email providers | FR-601, FR-602, EI-03, EI-04 | OTP and ticket delivery unproven | Open — unowned |
| **Q-23** RPO strategy | NFR-303, ADR-A06 | Durability claim unverified | **Resolved 2026-12-02** — option A: synchronous in-country standby for ledger and payment records |
| **Q-DB-01…06** provider inventory semantics | FR-301/303/304, NFR-401 | Inventory and reconciliation unverified | Q-DB-06 resolved 2026-12-02 (literal NFR-401); Q-DB-01–05 open |

Consistency findings against this baseline — including eight `Must`
requirements with no acceptance criteria — are tracked in
[`CONFORMANCE_AUDIT.md`](CONFORMANCE_AUDIT.md). That document proposes
amendments; it does not change requirement text.

## 10. Traceability

| Requirement group | Decisions applied | Stories |
| --- | --- | --- |
| Identity (3.1) | D-06, ADR-A04 | US-01 … US-05 |
| Search (3.2) | D-04, D-01 | US-06, US-07 |
| Booking (3.3) | D-04, ADR-A05 | US-08 … US-12 |
| Payment (3.4) | ADR-A05, ADR-0003 | US-13 … US-16 |
| Ticketing (3.5) | ADR-A05 | US-17 |
| Notifications (3.6) | ADR-A01 | US-18 |
| Operator (3.7) | D-06, Q-14 | US-19, US-20 |
| Admin (3.8) | D-06, ADR-A04 | US-21 |
| Compliance (3.9) | PDPO 2025 | US-22 |

## 11. Glossary

| Term | Meaning |
| --- | --- |
| **Booking** | A passenger's order for one or more seats on one journey. |
| **Hold** | A temporary provider-side reservation that expires if unpaid. |
| **Fulfilment** | Confirming the booking with the provider and issuing the ticket. |
| **Provider** | The authorised source of inventory and fulfilment (EI-01). |
| **Passenger** | Authenticated end customer and the only role that can buy. |
| **Operator** | Internal service staff (scope open, Q-14). |
| **Admin** | Internal platform administrator. |
| **PSP / PSO** | Payment service provider / payment system operator licensed by Bangladesh Bank. |
| **PDPO** | Personal Data Protection Ordinance, 2025. |
| **MoSCoW** | Must / Should / Could / Won't prioritisation. |

## 12. Out of scope

See [`MVP_SCOPE.md`](MVP_SCOPE.md) for what is excluded and why.
