# System Architecture — Railway Ticket Booking System

**Status:** Approved — Stage 5, owner approval 2026-12-02
**Stage:** 5 (System Architecture)
**Date:** 2026-12-02
**Replaces:** the Stage 3 draft of this document (moved from
`docs/03-architecture/ARCHITECTURE.md`). Content is consolidated, not forked.
**Architecture ADRs:** A01–A10, all `Accepted`. A03 is conditional on Q-18; A06
approves the residency and topology decision, not the provider.

---

## 1. Scope and basis

This document is the architecture baseline for a consumer rail-ticket booking
product in Bangladesh, sold through a contracted distributor behind a provider
port. It consolidates the Stage 3 draft with everything approved since.

**Inputs**

| Input | Source | Effect on this document |
| --- | --- | --- |
| 76 functional (one retired), 50 non-functional requirements (approved 2026-12-01; amended 2026-12-02) | `02-requirements/REQUIREMENTS.md` | Drivers, quality targets, cross-cutting controls |
| Roles and product boundary | ADR-0001, ADR-0002, ADR-0004 | Actors, authorisation model, MVP scope |
| Provider-posture decision | ADR-0003 | Port-and-adapter integration style |
| 35-table data design, 12 transaction boundaries | `06-database/` | Entity ownership, transaction rules |
| Payment gateway selection | ADR-A07 | `PaymentPort` implementation, IPN handling |
| Residency commitment | ADR-A06, NFR-604, CON-008 | Deployment topology, telemetry rules |
| Conformance audit findings | `02-requirements/CONFORMANCE_AUDIT.md` | Controls that must become requirements; open decisions cited |

**Out of scope:** API contracts, security design detail, provider field mapping,
runbooks, test plans. Those belong to later stages and are listed in
`docs/README.md` §1.

**Status discipline.** This document and ADR-A01…A10 were approved on
2026-12-02. Two acceptances carry explicit limits: A03 is conditional on the
owner's stack experience (Q-18), and A06 approves the residency and topology
decision while vendor selection remains open (Q-15c). Accepted ADRs are
immutable; changing one requires a superseding ADR, not an edit.

## 2. Architecture principles

1. **One deployable, strict internal boundaries.** Modules are cheap to keep
   separate in code and expensive to keep separate across a network. Split only
   when a measurement demands it.
2. **The provider owns inventory; we own the record.** Seats and fares are the
   distributor's facts. Bookings, money and audit are ours, and must be
   defensible without the provider's cooperation.
3. **Money is append-only.** Balances are derived from entries, never
   overwritten. Corrections are compensating entries.
4. **Ephemeral state never becomes authoritative.** Redis and caches may be
   lost without losing a booking or a taka.
5. **Compliance shapes topology, not just policy.** If data may not leave the
   country, the runtime does not leave the country.
6. **Prefer the boring mechanism.** Database constraints over application
   vigilance; a queue table over a broker; a hosted payment page over card
   capture.

## 3. Architectural drivers

| # | Driver | Consequence |
| --- | --- | --- |
| 1 | A seat or a payment must never be double-sold or lost | Strong transactional core; provider authoritative for seats; append-only ledger |
| 2 | The distributor may not materialise (B-01) | Integration behind a port; a simulated provider is a first-class implementation, not a stub |
| 3 | Small team, single market, one provider (Q-17 open) | Modular monolith, one language, two build artefacts: a web image, and one application image running as API and worker |
| 4 | PDPO 2025 applies to identity, contact and payment data | In-country processing and storage; PII stripped before telemetry leaves; minimisation, retention, audit |
| 5 | Passengers on mobile networks | Server rendering, strict performance budgets, low-JS fallbacks |
| 6 | Peak demand around holiday releases | Admission queue, rate limits, idempotency, graceful degradation |
| 7 | The domain is regulated and auditable | Constraints in the database; audit written by construction, not by remembering |
| 8 | Provider semantics are partly unknown (Q-DB-01…06) | Anti-corruption layer; reconciliation instead of trusting provider state |

## 4. C4 Level 1 — System context

```mermaid
flowchart LR
  passenger(["Passenger"])
  operator(["Operator"])
  admin(["Admin"])

  system["Railway Ticket Booking Platform"]

  rail[("Railway distributor API")]
  psp[("SSLCOMMERZ<br/>payment gateway")]
  msg[("SMS / email provider")]

  passenger -->|"books and manages journeys, HTTPS"| system
  operator -->|"runs day-to-day service operations"| system
  admin -->|"administers users, roles, configuration"| system

  system -->|"search, fares, hold, book, cancel"| rail
  system -->|"initiate, IPN, validate, refund"| psp
  system -->|"OTP and booking notifications"| msg
```

| External system | Relationship | Status |
| --- | --- | --- |
| Railway distributor | Outbound API + webhook; source of truth for inventory and fulfilment | Uncontracted (B-01); simulated implementation stands in |
| SSLCOMMERZ | Redirect to hosted payment page, unsigned IPN, validation API, refund API | Selected (ADR-A07); commercial terms to contract |
| SMS provider | One-time passwords and ticket links | Undetermined (EI-03, Q-22) |
| Email provider | Transactional booking mail | Undetermined (EI-04, Q-22) |

All three sit behind owned ports. The context diagram shows what we depend on,
not what we are coupled to.

## 5. C4 Level 2 — Containers

```mermaid
flowchart TB
  subgraph client["Client"]
    browser["Browser<br/>responsive web, low-JS baseline"]
  end

  cdn["CDN<br/>static and non-personal assets only"]

  subgraph bd["Bangladesh — single country"]
    subgraph platform["Platform"]
      web["Web app<br/>Next.js, SSR/ISR<br/>passenger and back-office routes"]
      api["API<br/>NestJS modular monolith<br/>REST + OpenAPI"]
      worker["Worker<br/>same image, separate process<br/>outbox, schedules, reconciliation"]
      db[("PostgreSQL<br/>system of record")]
      cache[("Redis<br/>sessions, limits, idempotency, snapshots")]
      store[("Object storage<br/>ticket PDFs and QR artefacts")]
    end
    backup[("Backups<br/>in-country, encrypted")]
  end

  rail[("Distributor API")]
  psp[("SSLCOMMERZ")]
  msg[("SMS / email")]

  browser -->|HTTPS| cdn
  cdn --> web
  web -->|"REST/JSON, server-side only"| api
  api --> db
  api --> cache
  api --> store
  api -->|"adapter"| rail
  api -->|"adapter"| psp
  worker --> db
  worker --> cache
  worker --> store
  worker -->|"adapter"| rail
  worker -->|"adapter"| psp
  worker --> msg
  psp -->|"IPN, acknowledged then validated"| api
  db --> backup
```

| Container | Responsibility | State | Scaling |
| --- | --- | --- | --- |
| Web app | Rendering, routing, form state, session-aware UI | None | Stateless, horizontal |
| API | Domain logic, authorisation, orchestration, persistence | None (sessions in Redis) | Stateless, horizontal |
| Worker | Outbox delivery, hold expiry, reconciliation, document rendering | None | Competing consumers, at-least-once |
| PostgreSQL | Durable state, constraints, transactional integrity | Authoritative | Vertical first, read replica later |
| Redis | Sessions, rate limits, idempotency keys, short-TTL snapshots | Ephemeral | Managed, replicated |
| Object storage | Immutable ticket artefacts | Authoritative for artefacts | Effectively unbounded |
| CDN | Static assets, public journey pages | Ephemeral | Global |

**Why the web tier is separate from the API.** The API is the only holder of
provider and gateway credentials. Keeping it behind a server-rendered web tier
means no secret reaches the browser, and a future mobile or partner client can
reuse the same API instead of forking domain logic. The web tier holds no domain
rules — it renders and calls.

**Why the worker is a separate process, not a separate service.** It runs the
same image with a different entrypoint, so there is nothing to version or deploy
independently, but a slow notification burst cannot starve request handling.

## 6. Components and responsibilities

The API is one deployable with enforced module boundaries. Modules publish
interfaces; they never read another module's tables.

| Module | Responsibility | Owned data | Must not |
| --- | --- | --- | --- |
| **Identity & Access** | Accounts, credentials, sessions, roles, staff MFA | `account`, `credential`, `session`, `role_assignment` | Know about bookings or payments |
| **Passenger Profile** | Traveller details, contact preferences, consent | `passenger_profile`, `consent` | Decide booking eligibility |
| **Catalogue** | Read-only mirror of stations, trains, schedules, coaches, fares | `station`, `train`, `service`, `coach`, `fare` | Serve stale data without flagging staleness |
| **Search & Availability** | Journey search, fare display, short-lived snapshots | `availability_snapshot` (disposable) | Confirm a seat |
| **Booking** | Booking lifecycle and state machine | `booking`, `booking_item`, `booking_event` | Move money |
| **Payment** | Payment intents, IPN validation, refunds, ledger | `payment_intent`, `payment_event`, `refund`, `ledger_entry` | Confirm a booking |
| **Ticketing** | Ticket issuance, document rendering, QR payloads | `ticket`, `ticket_document` | Issue before `CONFIRMED` |
| **Notification** | Outbox-driven SMS and email with retries | `outbox`, `delivery_attempt` | Block a booking transaction |
| **Back Office** | Operator and admin workflows, support actions | `support_note` | Bypass audit |
| **Administration** | Role assignment, configuration, feature flags | `configuration`, `role` | Read payment credentials (none exist) |
| **Audit** | Append-only record of privileged and financial actions | `audit_entry` | Be updated or deleted |
| **Integration** | Provider adapters, mapping, credentials, health, sync state | `provider_sync_state` | Leak provider payloads into domain tables |

### Boundary rules

- A module exposes a service interface; callers depend on that interface, not
  on tables.
- Cross-module reads go through the owning module or an explicitly published
  read model. Ad-hoc joins across module tables are forbidden.
- Each table has exactly one owning module, recorded in the schema.
- Boundary violations fail the build (dependency rules + schema ownership check),
  so this is enforced mechanically rather than at review time. Tooling choice is
  an implementation detail for a later stage.

### Booking state machine

`DRAFT → PENDING_HOLD → AWAITING_PAYMENT → PAID → CONFIRMED → COMPLETED`, with
terminal `EXPIRED`, `CANCELLED`, `REFUNDED`, `FAILED`.

Every transition is persisted as a `booking_event`, guarded by an optimistic
version check so a duplicated webhook cannot advance a booking twice. Failure
paths are explicit: a payment that arrives after `EXPIRED` triggers a refund
rather than a resurrection.

### Core entities

| Entity | Purpose | Key invariant | Requirement |
| --- | --- | --- | --- |
| `account` | Sign-in identity | Unique verified identifier | FR-101, FR-103 |
| `credential` | Password hash, TOTP secret | Never logged or exported | FR-102, FR-108 |
| `session` | Server-side session | Revocable, expiry enforced | FR-105 |
| `passenger_profile` | Traveller details | Data minimisation | FR-106, FR-302 |
| `consent` | Versioned consent records | Append-only; withdrawal recorded | FR-901 |
| `booking` | Order aggregate | State machine; optimistic version | FR-303, FR-309 |
| `booking_item` | Seat/passenger line | Seat conflict prevented by constraint | NFR-401 (see §15) |
| `booking_event` | Transition history | Append-only | FR-309 |
| `cancellation` | Cancellation quote and decision | Quote preserved as shown; at most one accepted | FR-312 |
| `payment_intent` | Payment attempt | One active intent per booking | FR-402, FR-404 |
| `payment_event` | Provider callback record | Unique provider event ID | FR-403, NFR-402 |
| `refund` | Refund instruction | At most one per cancellation | FR-407 |
| `ledger_entry` | Money movements | Append-only, integer minor units | NFR-403, NFR-405 |
| `ticket` | Issued ticket | Only after `CONFIRMED` | FR-501 |
| `ticket_document` | Rendered PDF/QR | Immutable once issued | FR-503, FR-504 |
| `outbox` | Pending notifications | At-least-once, retryable | FR-603 |
| `audit_entry` | Privileged action log | Append-only, no deletion | FR-805, FR-806 |

This is the architecture view. The authoritative expansion — attributes, keys,
constraints, indexes and retention — is `06-database/DATABASE_SCHEMA.md`.

## 7. Architecture style: modular monolith versus microservices

The default in this domain is a strong transactional core. Booking, payment and
ticketing change together and must agree about the same seats and the same money.

| Criterion | Modular monolith | Microservices | Weight here |
| --- | --- | --- | --- |
| Cross-domain consistency | One transaction | Sagas and compensation | **Decisive** |
| Independent scaling | Whole process | Per service | Not yet needed |
| Failure isolation | Shared blast radius | Per service | Not yet needed |
| Deployment cost | One pipeline | Mesh, contracts, versions | Team size unknown (Q-17) |
| Contract overhead | Internal interfaces | Versioned network APIs | Small team |
| Time to first release | Lowest | Highest | Pilot |

**Decision:** modular monolith with enforced boundaries, a separate worker
process and a separate web tier (ADR-A01).

**What would justify extraction** — and nothing else will:

1. A module cannot meet its latency budget inside the shared process after
   profiling.
2. One module needs sustained independent scaling the rest does not.
3. A module's failure profile makes the platform miss NFR-301.
4. A compliance boundary requires separate data processing for one module.

Each trigger requires evidence and a superseding ADR. "It felt cleaner" is not a
trigger.

**What this costs.** One deployment means one bad release affects everything, and
a hot module can consume the whole process. Mitigations: worker isolation,
per-route rate limits, admission control, and module-level circuit breakers.

## 8. Technology evaluation

Evaluation criteria, in order: does it satisfy the approved requirements; can a
small team operate it; does it keep an exit path; is it boring enough to trust
with money.

| Layer | Recommendation | Main alternative | Decision basis | ADR |
| --- | --- | --- | --- | --- |
| Language | TypeScript on Node.js LTS | Java 21 / Kotlin | One language across web and API; shared validation types | A03 |
| Frontend | Next.js App Router, React, Tailwind, TanStack Query, React Hook Form, Zod | Vite + React SPA | Server rendering for mobile networks and route SEO | A08 |
| Backend | NestJS on Fastify, modular monolith | Spring Boot | Explicit modules without a second language | A01 |
| Data access | Drizzle ORM + node-postgres | Prisma | Visible SQL and explicit locking in money paths | A02 |
| Database | PostgreSQL | MySQL | Constraints, real transactions, `JSONB`, `SKIP LOCKED` | A02 |
| Cache | Redis / Valkey | Memcached | Sessions, limits, idempotency, snapshots | A09 |
| Object storage | S3-compatible, in-country | Local disk | Durable, immutable artefacts, pre-signed access | A10 |
| Auth | First-party sessions, RBAC, TOTP for staff | Keycloak / managed IdP | No extra personal-data processor; full consent control | A04 |
| Payments | SSLCOMMERZ behind `PaymentPort` | Direct MFS integrations | No card data; one contract; adapter exit path | A07 |
| Notifications | Local SMS aggregator + email API, behind ports | Self-hosted SMTP | Deliverability and OTP latency; provider TBD (Q-22) | A05 |
| Observability | OpenTelemetry + hosted backend | Self-hosted Grafana | Small team cannot operate monitoring | — |
| CI/CD & IaC | GitHub Actions, containers, Terraform | Managed build service | Fits repository and review flow | — |

Per-choice justification, rejected alternatives and costs are in
[`TECH_STACK.md`](TECH_STACK.md). Two choices remain conditional: the language
stack depends on the owner's experience (Q-18), and the operating model depends
on whether an in-country managed platform exists (Q-15c). Neither changes the
architecture; both change the amount of work.

## 9. Data flows

Detailed sequence and state diagrams live in [`DATA_FLOWS.md`](DATA_FLOWS.md):

| # | Flow | Trigger |
| --- | --- | --- |
| 1 | Journey search and availability | Passenger query |
| 2 | Booking creation and seat hold | Passenger selection |
| 3 | Payment and IPN validation | Gateway redirect and callback |
| 4 | Fulfilment and ticket issuance | Confirmed payment |
| 5 | Cancellation and refund | Passenger or operator action |
| 6 | Notification delivery | Any domain event |
| 7 | Reconciliation and orphan recovery | Schedule |
| 8 | Administrative and audit actions | Staff action |
| 9 | Privacy export and deletion | Data-subject request |

Two rules apply to every flow:

- **No network call inside a database transaction.** Provider and gateway calls
  happen between transactions, with explicit intermediate states.
- **External events are hints until validated.** Nothing an external system
  asserts becomes authoritative without a server-side check.

## 10. Cross-cutting concerns

| Concern | Approach |
| --- | --- |
| Authentication | Server-side sessions in `httpOnly`, `Secure`, `SameSite` cookies; Argon2id hashing; TOTP MFA for Operator and Admin |
| Authorisation | RBAC over the three roles (ADR-0004), enforced at the API, never in the UI alone; operator scope is not "admin with fewer buttons" |
| Money | Integer minor units in BDT; no floating point anywhere in the path; every movement in an append-only ledger |
| Idempotency | `Idempotency-Key` on booking creation; unique provider event IDs; replay-safe handlers; repeated refunds return the existing refund |
| Consistency | Booking and payment state change in local transactions; provider agreement achieved by explicit states plus reconciliation, not distributed transactions |
| Reliability | Transactional outbox, bounded retries with backoff, circuit breakers, explicit timeouts on every external call |
| Privacy | Minimisation, purpose-limited consent, retention schedule, encryption at rest and in transit, DSAR support, in-country storage (NFR-601…NFR-608) |
| Observability | OpenTelemetry traces, structured logs with correlation and booking IDs, RED/USE metrics, audit trail |
| Security baseline | OWASP ASVS Level 2 as the target profile; dependency scanning; secret rotation in CI |
| Gateway credentials | SSLCOMMERZ carries `store_passwd` in request query strings; request URLs are redacted before any log, trace or error report; only `tran_id` is retained |
| Failure handling | Search degrades to a labelled stale snapshot; booking fails closed, never optimistically |
| Time | All timestamps stored in UTC; BDT is a presentation concern; hold expiry is computed from provider responses, not local clocks alone |

## 11. Deployment architecture

```mermaid
flowchart LR
  subgraph internet["Internet"]
    users["Passengers and staff"]
  end

  subgraph edge["Edge — non-personal only"]
    cdn["CDN"]
  end

  subgraph bd["Bangladesh — primary site"]
    lb["Load balancer<br/>fixed public egress IP"]
    webc["Web containers"]
    apic["API containers"]
    workc["Worker containers"]
    pg[("PostgreSQL primary")]
    rd[("Redis")]
    obj[("Object storage")]
  end

  subgraph dr["Bangladesh — recovery site"]
    pg2[("PostgreSQL standby")]
    obj2[("Object storage replica")]
  end

  users --> cdn --> lb
  lb --> webc
  webc --> apic
  apic --> pg
  apic --> rd
  apic --> obj
  workc --> pg
  pg -->|"sync for ledger and payments; async otherwise"| pg2
  obj --> obj2
  apic -->|"registered IP"| psp[("SSLCOMMERZ")]
  workc -->|"registered IP"| rail[("Distributor")]
```

| Concern | Position |
| --- | --- |
| **Topology** | Two build artefacts: a web image, and one application image running as API and worker entrypoints behind a load balancer |
| **Residency** | Processing, primary database, object storage and backups inside Bangladesh; CDN serves static and non-personal content only (ADR-A06) |
| **Recovery** | Second in-country site; no cross-border replication. Ledger entries and payment records commit synchronously to the standby (RPO 0); other data replicates asynchronously (RPO ≤ 5 minutes) — decided 2026-12-02 |
| **Egress** | Fixed registered public IP for SSLCOMMERZ (CON-011); the same constraint applies to any IP-whitelisting integration |
| **Environments** | Development; staging with a simulated provider; production. Staging never points at live inventory |
| **Secrets** | Held in a managed secret store or encrypted configuration; never in images, never in query strings we log |
| **Release** | Images built in CI, migrations as a gated step, rollback by image tag; no manual production changes |
| **Backups** | Automated, encrypted, in-country; restore rehearsed because an untested backup is a hope |

**The egress constraint is architectural, not operational.** A registered IP
means no ephemeral NAT and no per-request rotation. Any future integration with
IP whitelisting must fit the same shape or be rejected.

## 12. Scalability and reliability

### Scaling model

| Tier | First move | Then |
| --- | --- | --- |
| Web | More replicas | Static route caching at the CDN |
| API | More replicas (stateless) | Read replicas for catalogue and reporting |
| Worker | More consumers on the outbox | Partition by event type |
| PostgreSQL | Vertical | Read replica; partition by travel date |
| Redis | Vertical | Managed replica, then cluster (unlikely at pilot) |
| Object storage | Nothing | Lifecycle rules for superseded artefacts |

### Capacity envelope

The approved targets (NFR-501…NFR-504) are the design point: 100 concurrent
sessions, 5 bookings per second with a 20/s burst, 100 cached searches per
second, and 5,000 sessions held in an admission queue during a release. The
queue is a product feature — a waiting room that never errors — not just
backpressure.

### Degradation matrix

| Failure | Behaviour | Effect on passengers |
| --- | --- | --- |
| Distributor search fails | Serve the last snapshot with an explicit staleness warning | Can browse; booking may still fail |
| Distributor booking fails | Booking fails closed with a clear error | No phantom confirmation |
| SSLCOMMERZ unavailable | Payment step unavailable; holds expire normally | Retry or expire |
| IPN lost | Worker polls the Transaction Query API | Payment still reconciles |
| Redis unavailable | Sessions fail closed; limits degrade to conservative in-process values; idempotency falls back to database constraints | Re-authentication; no double booking |
| Object storage unavailable | Ticket issuance deferred; booking stays `CONFIRMED` | SMS link arrives late |
| Worker backlog | Notifications delayed; payment path unaffected | Late notifications |
| Primary database unavailable | Failover to standby; RTO target 4 hours | Downtime |

**RPO position (decided 2026-12-02).** NFR-303 is met by synchronous commit to
the in-country standby for `ledger_entry` and payment records (RPO 0), with
asynchronous replication for everything else (RPO ≤ 5 minutes). The cost is
explicit: writes on those paths wait for the standby, so standby health becomes
a write-path dependency.

**Known single points of failure:** the primary database and the load balancer.
Both are accepted for a pilot with a second-site recovery target, and both are
revisited if availability targets tighten.

## 13. Major architectural trade-offs

| # | Trade-off | Chosen | Gave up | Mitigation | Revisit when |
| --- | --- | --- | --- | --- | --- |
| 1 | Consistency vs independent scaling | Modular monolith | Per-module scaling, isolated failure | Worker split; extraction triggers (§7) | A measured trigger fires |
| 2 | Simplicity vs deployment options | Separate web tier calling the API | One fewer process to run | Web holds no domain logic | A second client needs a BFF |
| 3 | Correctness vs latency | Database constraints and explicit locks | Some write throughput | Vertical scaling first | Write contention is measured |
| 4 | Revocation vs statelessness | Server-side sessions | No pure stateless API | Redis is already required | Multi-region active-active |
| 5 | Consistency vs provider availability | Two-phase booking, no network call in a transaction | A window between booking and hold | Orphan recovery job (audit A5) | Provider guarantees atomic booking |
| 6 | Simplicity vs durability | Transactional outbox in PostgreSQL | Broker-grade throughput | `SKIP LOCKED`, bounded retries | Outbox volume dominates |
| 7 | PCI scope vs checkout control | Hosted payment page | Redirect latency, less control | Validate before use; amount check | Direct acquiring is contracted |
| 8 | Compliance vs managed convenience | In-country hosting | Hyperscaler managed services | Terraform, self-managed substrate | Legal classification changes |
| 9 | Accuracy vs availability of search | Short-TTL snapshots, labelled staleness | Always-fresh results | TTL seconds, not minutes | Provider offers push updates |
| 10 | Literal NFR-401 vs real occupancy | Whole-journey occupancy for MVP | Segment reuse revenue and realism | Decided literal 2026-12-02; provider confirmation needed before any amendment (Q-DB-03) | NFR-401 is amended |
| 11 | Immutability vs storage cost | Append-only ledger and immutable artefacts | Storage growth | Retention schedule, lifecycle rules | Volume costs exceed benefit |
| 12 | Availability vs correctness under load | Admission queue | Some users wait | Waiting room that never errors | Capacity exceeds bursts |

Trade-offs 10 and 4 depend on open decisions. They are recorded so that whoever
revisits them sees what was already weighed, not just what was chosen.

## 14. Architecture decision records

| ADR | Decision | Status |
| --- | --- | --- |
| [A01](decisions/ADR-A01-modular-monolith.md) | Modular monolith, not microservices | Accepted |
| [A02](decisions/ADR-A02-postgresql-system-of-record.md) | PostgreSQL as the sole system of record | Accepted |
| [A03](decisions/ADR-A03-typescript-end-to-end.md) | TypeScript end to end | Accepted (conditional on Q-18) |
| [A04](decisions/ADR-A04-server-side-session-auth.md) | Server-side sessions, RBAC, MFA for staff | Accepted |
| [A05](decisions/ADR-A05-provider-ports.md) | External systems behind owned ports | Accepted |
| [A06](decisions/ADR-A06-in-country-hosting.md) | In-country hosting, single country, two sites | Accepted (provider open, Q-15c) |
| [A07](decisions/ADR-A07-sslcommerz-payment-gateway.md) | SSLCOMMERZ as the payment gateway | **Accepted** |
| [A08](decisions/ADR-A08-server-rendered-frontend.md) | Server-rendered frontend, no token in the browser | Accepted |
| [A09](decisions/ADR-A09-redis-ephemeral-state.md) | Redis for ephemeral state only | Accepted |
| [A10](decisions/ADR-A10-in-country-object-storage.md) | In-country object storage for ticket artefacts | Accepted |

## 15. Risks and open questions

| ID | Item | Architectural impact |
| --- | --- | --- |
| B-01 | Distributor uncontracted | Real integration unproven; blocks go-live and live payments |
| Q-15c | In-country provider capability | Decides managed platform versus self-managed substrate |
| Q-18 | Owner's language and framework | May replace the stack in §8; architecture survives |
| Q-19 | Merchant-of-record status | Changes who holds funds and who contracts the distributor |
| Q-20 | Seat-level selection availability | Degrades UX from seat picking to class selection |
| Q-22 | SMS and email providers unselected | Delivery paths designed but unproven |
| Q-07b | Launch instrument set | Changes enabled instruments, not module boundaries |
| Q-21 | Pilot route capacity | Validates or corrects the capacity envelope |

Provider reconciliation, catalogue staleness and credential redaction are now
requirements — FR-314, NFR-206 and NFR-109 — following the 2026-12-02
amendments. Still open: NFR-604's legal status (Q-15a) and the provider
semantics behind Q-DB-01–05.

## 16. Deliberately deferred

Microservices, a service mesh, event sourcing as the primary model,
multi-region active-active, a data warehouse, native mobile apps, a B2B/agent
tier, dynamic pricing, and a message broker in front of the outbox. Each would
require a superseding ADR with a measured justification.
