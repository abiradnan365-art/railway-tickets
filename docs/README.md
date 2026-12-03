# Documentation

Project documentation for the Railway Ticket Booking System.

**Current stage:** Stage 6 (UI/UX Design) **Approved** 2026-12-03. Stage 6
(Database Engineering) is **Approved** (2026-12-02); Stage 5 architecture is
**Approved**; Stage 2 requirements are approved (2026-12-01). All architecture
ADRs A01–A10 are **Accepted**, with A03 conditional on Q-18 and A06 approving
topology rather than vendor. ADR-0005 records the MVP UI defaults for unresolved
provider inputs.
**Single source of truth:** the approved documents under `docs/`. Instructions
for agents and contributors: [`../AGENTS.md`](../AGENTS.md).

---

## 1. Document map

Folders are created when a stage produces them; unused folders are not
scaffolded in advance. Stage-numbered folders keep reading order obvious.

| Path | Purpose | Status |
| --- | --- | --- |
| `docs/README.md` | Index, conventions, ADR process, current stage | **Created** |
| `docs/01-discovery/` | Problem statement, target market, integration strategy, verified facts, constraints, risks, open questions | **Created** |
| `docs/02-requirements/` | Requirements baseline, user stories, MVP scope, payment model, hosting and residency analysis, conformance audit | **Created** |
| `docs/05-architecture/` | System architecture, data flows, technology stack, architecture ADRs | **Approved** — API contracts and security design not yet written |
| `docs/06-database/` | Schema, ER diagrams, relationships, indexing, transaction design and concurrency | **Approved** — 2026-12-02 |
| `docs/06-ui-ux/` | User flows, wireframes, design system and accessibility | **Approved** — 2026-12-03 |
| `docs/07-integration/` | Provider contracts, adapter design, field mapping, reconciliation | Reserved |
| `docs/08-delivery/` | Stage gates, roadmap, risk / assumption / blocker register | Reserved |
| `docs/09-operations/` | Environments, deployment, observability, runbooks | Reserved |
| `docs/decisions/` | Architecture Decision Records | **Created** |

**Stage and folder numbering.** Stage numbers follow the order stages were
requested; folder numbers follow the order work was consolidated, so they do not
always match. `03-architecture/` (the Stage 3 draft) was moved to
`05-architecture/` and renamed `SYSTEM_ARCHITECTURE.md` at Stage 5.
`04-database/` (the Stage 4 draft) was moved to `06-database/` at Stage 6 and
split into the five requested documents. Stage 4 was requested twice with
different subjects (MVP/scope definition, then database engineering); the first
produced no documents and was superseded, so product scope remains owned by
`02-requirements/MVP_SCOPE.md`. Stage 6 was also requested twice (database
engineering, then UI/UX design); both folders carry `06`, and neither is a copy
of the other. `03-architecture/`, `04-database/` and `04-project-scope/` no
longer exist, and no parallel copy is kept.

## 2. Conventions

- **Format:** Markdown, English, one topic per document.
- **Naming:** kebab-case; `NN-topic.md` where reading order matters; project
  ADRs as `ADR-NNNN-short-title.md`, architecture ADRs as
  `ADR-A-NN-short-title.md`.
- **Status header:** every document starts with a status line:
  `Status: Draft | In review | Approved | Superseded by <path>`.
- **Structure:** short sections, tables for lists of items, no narrative filler.
- **Citations:** any external factual claim carries its source URL inline.
- **Terminology:** one glossary, owned by `docs/02-requirements/`; use its terms
  everywhere else.
- **Requirement IDs:** stable, never reused, prefix by type (`FR-`, `NFR-`,
  `US-`, `CON-`) — see Stage 2.

## 3. Source-of-truth discipline

- Amend the existing document in place; do not create a parallel version.
- When a document is replaced, mark it `Superseded by <path>` and keep it.
- Decisions that change an approved document require an ADR first.

## 4. Architecture Decision Records

- **Two locations:** `docs/decisions/` holds project and product decisions;
  `docs/05-architecture/decisions/` holds architecture decisions. One decision
  per record; numbering is sequential within each location and never reused.
- Lifecycle: `Proposed` → `Accepted` → `Superseded`.
- Immutable once `Accepted`; a later ADR supersedes it.
- `Proposed` means written and awaiting your review. Current state: project
  decisions ADR-0001/0002/0004/0005 and ADR-A07 are `Accepted`; architecture ADRs
  A01–A10 were accepted on 2026-12-02. A03 is conditional on Q-18, and A06's
  acceptance covers the topology rather than the vendor. ADR-0003 remains
  `Proposed`, blocked by B-01.
- Required sections: `Status`, `Context`, `Decision`, `Rationale`,
  `Alternatives considered`, `Consequences`, `Related documents`.

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-0001](decisions/ADR-0001-target-market-bangladesh.md) | Target market is Bangladesh; BDT; English UI first | Accepted |
| [ADR-0002](decisions/ADR-0002-consumer-only-single-route-pilot.md) | Consumer-only product; single-route MVP | Accepted |
| [ADR-0003](decisions/ADR-0003-railway-integration-posture.md) | Contracted distributor behind a provider port | Proposed (blocked by B-01) |
| [ADR-0004](decisions/ADR-0004-user-role-model.md) | Three user roles: Passenger, Operator, Admin | Accepted |
| [ADR-0005](decisions/ADR-0005-mvp-ui-defaults.md) | MVP UI defaults for unresolved provider and commercial inputs | Accepted (2026-12-03) |

### Architecture ADRs — `docs/05-architecture/decisions/`

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-A01](05-architecture/decisions/ADR-A01-modular-monolith.md) | Modular monolith with enforced module boundaries | Accepted (2026-12-02) |
| [ADR-A02](05-architecture/decisions/ADR-A02-postgresql-system-of-record.md) | PostgreSQL as the sole system of record | Accepted (2026-12-02) |
| [ADR-A03](05-architecture/decisions/ADR-A03-typescript-end-to-end.md) | TypeScript end to end | Accepted — conditional on Q-18 |
| [ADR-A04](05-architecture/decisions/ADR-A04-server-side-session-auth.md) | Server-side sessions, RBAC, MFA for staff | Accepted (2026-12-02) |
| [ADR-A05](05-architecture/decisions/ADR-A05-provider-ports.md) | External systems behind owned provider ports | Accepted (2026-12-02) |
| [ADR-A06](05-architecture/decisions/ADR-A06-in-country-hosting.md) | In-country hosting, single country, two sites | Accepted — provider open (Q-15c) |
| [ADR-A07](05-architecture/decisions/ADR-A07-sslcommerz-payment-gateway.md) | SSLCOMMERZ as the payment gateway | Accepted (owner decision 2026-12-01) |
| [ADR-A08](05-architecture/decisions/ADR-A08-server-rendered-frontend.md) | Server-rendered frontend; no credentials in the browser | Accepted (2026-12-02) |
| [ADR-A09](05-architecture/decisions/ADR-A09-redis-ephemeral-state.md) | Redis for ephemeral state only | Accepted (2026-12-02) |
| [ADR-A10](05-architecture/decisions/ADR-A10-in-country-object-storage.md) | In-country object storage for ticket artefacts | Accepted (2026-12-02) |

## 5. Adding a document

1. Confirm the document is a deliverable of the current stage.
2. Use the status header and the naming convention.
3. Add or update its row in the document map above.
4. If it encodes a decision, link the corresponding ADR.

## 6. Decision register

### 6.1 Decisions taken

| ID | Decision | Status | Record |
| --- | --- | --- | --- |
| D-01 | Market is Bangladesh | Confirmed by owner | ADR-0001 |
| D-02 | BDT; English UI first | Confirmed by owner | ADR-0001 |
| D-03 | Consumer-only (B2C) | Confirmed by owner | ADR-0002 |
| D-04 | Single-route MVP | Confirmed by owner | ADR-0002 |
| D-05 | Distributor integration behind a provider port | Conditional — blocked by B-01 | ADR-0003 |
| D-06 | Roles: Passenger, Operator, Admin | Confirmed by owner | ADR-0004 |
| D-07 | Payment gateway: SSLCOMMERZ, merchant of record | Confirmed by owner | ADR-A07 |
| D-08 | Conformance audit resolved: A1–A8 applied, NFR-303 option A (sync standby), NFR-401 literal, NFR-604 stays `U` with a precautionary commitment | Confirmed by owner 2026-12-02 | `02-requirements/CONFORMANCE_AUDIT.md` |
| A-01…A-10 | Architecture decisions | **Accepted 2026-12-02** (A03 conditional on Q-18; A06 provider open) | `05-architecture/decisions/` |

### 6.2 Open questions

| ID | Question | Status | Where analysed |
| --- | --- | --- | --- |
| Q-01 | Target market | Resolved — Bangladesh | ADR-0001 |
| Q-02 | Railway integration strategy | Conditional — distributor target, blocked by B-01 | ADR-0003 |
| Q-03 | Git branch name and first commit | Open | — |
| Q-04 / B-01 | Is any entity authorised to distribute BR inventory by API? | **Open — critical blocker** | DISCOVERY |
| Q-05 / B-02 | Which origin–destination pair is the pilot route? | Open | DISCOVERY |
| Q-06 | Web-only MVP, or is a native app mandatory? | Open — A-01 assumed | REQUIREMENTS §8 |
| Q-07 | Payment providers, instruments and custody | **Resolved as direction** — aggregator PSP + merchant of record; provider open | PAYMENT_MODEL |
| Q-07a | Which PSP/aggregator, on what terms? | **Resolved 2026-12-01** — SSLCOMMERZ (ADR-A07); commercial terms to contract | PAYMENT_MODEL §5 |
| Q-07b | Which instruments at launch? | Open | PAYMENT_MODEL §8 |
| Q-08 | Refund responsibility model | **Accepted 2026-12-01** — provider owns eligibility, we own experience and money movement | PAYMENT_MODEL §6 |
| Q-09 | Is Bangla required at launch? | Open — deferred | ADR-0001 |
| Q-10 | Identity/NID requirement at booking or travel | Open | REQUIREMENTS FR-302 |
| Q-11 | Operative PDPO text and compliance deadline | Open — legal | HOSTING_AND_RESIDENCY |
| Q-12 | Consumer-protection obligations for online ticket retail | Open — legal | DISCOVERY |
| Q-13 | Payment-service regulation applicability to our model | Partly analysed | PAYMENT_MODEL §4 |
| Q-14 | Scope of the Operator role | Open — organisational; UI actions are limited to FR-701…FR-707 (ADR-0005) | ADR-0004 |
| Q-15 | Hosting option under residency rules | Analysed, decision pending legal | HOSTING_AND_RESIDENCY |
| Q-15a | Do logs and backups count as stored personal data? | Open — legal | HOSTING_AND_RESIDENCY |
| Q-15b | Is a Chief Data Officer required? | Open — legal | HOSTING_AND_RESIDENCY |
| Q-15c | Which in-country providers meet the SLA? | Open | HOSTING_AND_RESIDENCY |
| Q-16 | MVP and future concurrency targets | **Confirmed 2026-12-01** — NFR-501…NFR-505 | REQUIREMENTS §4.5 |
| Q-17 | Team size and capacity | Open | — |
| Q-18 | Primary language/framework experience | Open — affects stack fit | TECH_STACK |
| Q-19 | Are we merchant of record? | Open — A-03 | PAYMENT_MODEL §4 |
| Q-20 | Does the provider expose seat-level selection? | Open — provider capability; MVP UI defaults to class-only until confirmed (ADR-0005) | REQUIREMENTS FR-301 |
| Q-21 | Pilot route capacity and expected demand | Open — validates NFR-501…NFR-505 | — |
| Q-DB-01…08 | Provider hold enumeration, hold timeout, segment reuse, refund settlement status, settlement report granularity, NFR-401 literalness, booking volume, reporting replica | Q-DB-06 **resolved 2026-12-02** (literal occupancy); Q-DB-05 owner: project owner; Q-DB-01–04, 07–08 open | `06-database/TRANSACTION_DESIGN.md` §14 |
| Q-UI-01…04 | Brand identity, enabled payment instruments, ticket QR format, Bangla localisation timing | Q-UI-01 deferred (placeholder); Q-UI-02/03 resolved for UI (provider-driven); Q-UI-04 resolved for MVP (English); external facts remain | `06-ui-ux/DESIGN_SYSTEM.md` §15, ADR-0005 |
| Q-22 | SMS and email provider selection | Open — owner: project owner | EI-03, EI-04 |
| Q-23 | RPO strategy | **Resolved 2026-12-02** — option A: synchronous standby for ledger and payment records; RPO ≤ 5 min otherwise | NFR-303, ADR-A06 |

Full fact, risk and blocker registers live in
[`01-discovery/DISCOVERY.md`](01-discovery/DISCOVERY.md); requirement-level
dependencies are in
[`02-requirements/REQUIREMENTS.md`](02-requirements/REQUIREMENTS.md) §9.
