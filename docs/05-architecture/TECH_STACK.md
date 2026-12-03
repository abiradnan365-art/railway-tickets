# Technology Stack — Railway Ticket Booking System

**Status:** Approved — Stage 5, owner approval 2026-12-02
**Stage:** 5 (System Architecture) — consolidates the Stage 3 draft
**Date:** 2026-12-02
**Supersedes:** the Stage 3 version (same document, revised in place)

---

## 1. Selection principles

1. **One language across the stack.** The team is small and the domain is
   transactional, not computational.
2. **Boring where it counts.** PostgreSQL and server-rendered sessions over
   novel persistence and token schemes.
3. **Exit paths over lock-in.** Every external dependency sits behind an adapter
   we own.
4. **Operable by one or two people.** Managed services where they exist; no
   infrastructure we cannot explain at 3 a.m.
5. **Fit the constraint, not the fashion.** In-country residency and a fixed
   egress IP eliminate several otherwise reasonable options.

Versions are described as "current LTS/stable" and must be pinned in the
lockfile at implementation time. **No dependency has been installed.**

## 2. Decision summary

| Layer | Choice | Confidence | Blocking question |
| --- | --- | --- | --- |
| Language | TypeScript on Node.js LTS | Conditional | Q-18 owner's experience |
| Frontend | Next.js App Router + React | High | Q-06 web-only MVP |
| Backend | NestJS on Fastify, modular monolith | High | — |
| Data access | Drizzle ORM + node-postgres | High | — |
| Database | PostgreSQL | High | — |
| Cache | Redis / Valkey | High | — |
| Object storage | S3-compatible, in-country | Medium | Q-15c provider capability |
| Authentication | First-party sessions + TOTP | High | — |
| Payments | SSLCOMMERZ behind `PaymentPort` | **Decided** | Q-07b launch instruments |
| SMS | Local aggregator behind a port | Low | Q-22 provider |
| Email | Transactional email API behind a port | Low | Q-22 provider |
| Observability | OpenTelemetry + hosted backend | Medium | Q-15 residency of telemetry |
| CI/CD | GitHub Actions + containers + Terraform | Medium | Q-17 team capacity |

"Confidence" means how much of the choice survives if an open question resolves
against it. A low-confidence row is still a real recommendation — it just has a
larger unverified surface.

## 3. Frontend

**Recommendation:** Next.js (App Router), React, Tailwind CSS, TanStack Query,
React Hook Form, Zod. Server components for journey and content routes; client
components only where interaction requires them.

**Gain:** server rendering improves first contentful paint on slow mobile
networks, and search-friendly route pages matter for a consumer travel product.
Route-segment caching keeps repeated journey pages cheap. Zod schemas are shared
with the API, so validation rules cannot drift.

**Cost:** a Node process to operate alongside the API, and a standing temptation
to put business logic in server actions. **Mitigation:** the web tier only
renders and calls the API. No domain rule lives in it, and review rejects any
attempt to add one.

**Rejected:** a plain Vite SPA gives simpler hosting but ships a large bundle to
low-end devices and loses server-side caching. A server-rendered monolith with no
separate API would be simpler still, but would block a future mobile client and
concentrate credentials in the render tier.

**Accessibility:** WCAG 2.2 AA is a requirement (NFR-701), not a preference, so
component choices must have accessible primitives. Headless libraries that ship
unstyled behaviour are preferred over ones that ship opinions.

Recorded in [ADR-A08](decisions/ADR-A08-server-rendered-frontend.md).

## 4. Backend

**Recommendation:** NestJS on Fastify, modular monolith, REST with an OpenAPI
contract. Two build artefacts: a web image, and one application image that runs
as API and worker entrypoints.

**Gain:** NestJS gives module boundaries, dependency injection and a testing
convention without a second language. Fastify's throughput is ample for the
approved capacity envelope (NFR-501). REST over OpenAPI keeps the contract
inspectable and code-generatable; the domain has no need for GraphQL's
client-driven queries.

**Cost:** framework ceremony (decorators, modules, providers) and a dependency
tree that must be watched. **Mitigation:** boundaries are enforced by tooling,
not convention; dependencies are reviewed at upgrade time.

**Rejected:** Spring Boot is a strong alternative with better long-term
enterprise support, but adds a second language and runtime to a small team.
Bare Express/Fastify without structure is cheaper to start and expensive to
maintain once twelve modules exist.

**Data access:** Drizzle ORM with explicit SQL migrations. **Gain:** visible SQL
in money paths, real `FOR UPDATE` / `SKIP LOCKED` support, no hidden N+1 or
implicit transaction behaviour. **Cost:** less magic than Prisma and more
hand-written mapping. **Mitigation:** repository layer per module, reviewed
queries for anything touching the ledger.

**Validation:** Zod at the edge, database constraints underneath. Application
validation is a courtesy; constraints are the guarantee.

Recorded in [ADR-A01](decisions/ADR-A01-modular-monolith.md) and
[ADR-A03](decisions/ADR-A03-typescript-end-to-end.md).

## 5. Modular monolith versus microservices

**Decision:** modular monolith. The full evaluation is in
[`SYSTEM_ARCHITECTURE.md`](SYSTEM_ARCHITECTURE.md) §7 and
[ADR-A01](decisions/ADR-A01-modular-monolith.md).

The short version: booking, payment and ticketing must agree about the same
seats and the same money. A network boundary between them converts a database
transaction into a saga with compensation, and buys independent scaling that no
measurement has asked for. The worker process already isolates the asynchronous
workload that would otherwise justify a second service.

**Extraction is allowed, but only on evidence:** a missed latency budget, a
sustained scaling asymmetry, a failure profile that breaks NFR-301, or a
compliance boundary. Each needs a superseding ADR.

**Rejected:** microservices and a service mesh. Also rejected: an unstructured
monolith, because boundaries that exist only in reviewers' heads disappear under
deadline pressure.

## 6. Database

**Recommendation:** PostgreSQL (current stable), single primary, in-country.

**Gain:** the booking domain needs multi-row atomicity, uniqueness under
concurrency, and constraints that survive bugs. PostgreSQL provides those, plus
`JSONB` for provider payloads, transactional DDL, partial indexes, and
`SKIP LOCKED` for the outbox. It is also the most likely managed database to be
available from an in-country provider, which matters for Q-15c.

**Cost:** vertical scaling limits; migrations require discipline; self-managed
operation if no managed option exists. **Mitigation:** expand/contract
migrations, forward-only and reviewed; read replicas for catalogue and
reporting; partitioning by travel date when volume justifies it.

**Rejected:** MySQL (weaker JSON and indexing ergonomics for provider payloads);
document stores (they weaken exactly the invariants this domain depends on);
SQLite (single-writer, wrong failure model for a multi-tenant booking service).

Schema, constraints and transaction boundaries are owned by
`06-database/DATABASE_SCHEMA.md` and `TRANSACTION_DESIGN.md`.

Recorded in [ADR-A02](decisions/ADR-A02-postgresql-system-of-record.md).

## 7. Authentication and authorisation

**Recommendation:** first-party accounts with Argon2id password hashing,
server-side sessions in `httpOnly`/`Secure`/`SameSite` cookies, RBAC over the
three approved roles, and TOTP MFA enforced for Operator and Admin.

**Gain:** immediate revocation, no token replay from `localStorage`, and role
changes that take effect on the next request. Session data is small and Redis is
already required for rate limiting and idempotency, so the marginal cost is low.
First-party auth avoids adding another personal-data processor, which matters
under PDPO residency.

**Cost:** a session lookup per request and a shared Redis dependency.
**Mitigation:** Redis is replicated; a session-store outage fails closed to
re-authentication rather than granting access.

**Authorisation shape:** permissions are checked at the API for every route.
The UI hides what a role cannot do, but hiding is not enforcement. Operator is a
distinct role with service-operation scope, not "admin with fewer buttons"
(Q-14 defines the boundary).

**Rejected:** JWT in browser storage (XSS-exfiltratable, revocation is
impractical); Keycloak or a managed IdP (operational weight and an extra
cross-border data flow for a three-role product).

Recorded in [ADR-A04](decisions/ADR-A04-server-side-session-auth.md).

## 8. Payment integration

**Recommendation:** SSLCOMMERZ behind an owned `PaymentPort`, using the hosted
payment page, the IPN callback, the validation API and the refund API
(ADR-A07, `Accepted`).

**Gain:** card data never enters our systems, reducing PCI scope to SAQ-A. One
aggregator contract covers cards, bKash, Nagad, internet banking and EMI. The
port keeps the exit path: a second acquirer or a direct MFS integration is a new
adapter, not a rewrite.

**Cost — and this is the risky part:**

- IPNs are unsigned; they are hints until validated server-side.
- Validation is a second network round trip.
- `store_passwd` travels in the request query string, so URLs must be redacted
  before they reach any log, trace or error report.
- Refund settlement is asynchronous and keyed on `bank_tran_id`.
- Live calls require a registered public IP (CON-011), which constrains the
  entire deployment's egress.
- Sandbox and live are separate stores with separate credentials.

**Mitigation:** treat every IPN as untrusted, re-validate, compare amount and
currency, keep handlers idempotent, and poll the Transaction Query API as a
fallback so a lost IPN never loses a payment. Credential redaction is required
by NFR-109 (added 2026-12-02): a control with a requirement behind it, not a
note in this document.

**Rejected:** direct MFS integrations (multiple contracts, more surface, no
benefit at pilot), and storing card data (unnecessary PCI exposure).

## 9. Email and notification services

**Recommendation:** a local SMS aggregator for OTP and ticket links, a
transactional email API for booking mail, both behind a `NotificationPort`.
Delivery is outbox-driven from PostgreSQL, not fire-and-forget.

**Gain:** deliverability and OTP latency matter more than control. A local
aggregator has better routes to Bangladeshi carriers than a global provider
relayed from abroad. The outbox means a provider outage delays messages instead
of losing them.

**Cost:** a vendor dependency and per-message pricing; SMS OTP is also an abuse
target. **Mitigation:** per-number and per-account rate limits, template
versioning, delivery attempt records, and a retry ceiling that surfaces
permanent failures rather than retrying forever.

**Provider status:** the providers themselves are **not selected** (Q-22;
EI-03/EI-04).
The design is provider-neutral on purpose. Selecting a provider is a procurement
step, not an architecture change.

**Rejected:** self-hosted SMTP (deliverability is a full-time problem), and
sending notifications synchronously inside booking transactions (a slow SMS
gateway must never delay a confirmed booking).

## 10. File storage

**Recommendation:** S3-compatible object storage located in Bangladesh, with
server-side encryption, immutable ticket artefacts and short-lived pre-signed
URLs.

**Gain:** ticket PDFs and QR assets survive container restarts, scale without
capacity planning, and are served without streaming through the API. Immutability
supports the audit requirement: an issued ticket is evidence, not a document to
be edited.

**Cost:** another service to secure and back up; pre-signed URL expiry must be
tuned so links in SMS still work when opened late. **Mitigation:** expiry longer
than realistic message-open delay, re-issue path for expired links, and
lifecycle rules for superseded artefacts subject to the retention schedule.

**Rejected:** local disk (state in containers, lost on redeploy); storing
documents as database blobs (bloats backups and the primary database for no
transactional benefit); an offshore bucket (violates residency).

Recorded in [ADR-A10](decisions/ADR-A10-in-country-object-storage.md).

## 11. Caching

**Recommendation:** Redis (or Valkey) for sessions, rate-limit counters,
idempotency keys, distributed locks and short-TTL availability snapshots. Never
as a system of record.

**Gain:** one dependency covers five needs that would otherwise each need a
mechanism. Sub-millisecond reads keep the session lookup off the database.

**Cost:** a shared dependency whose failure affects every request. **Mitigation:**
define behaviour per use: sessions fail closed (re-authenticate); rate limits
degrade to conservative in-process values; idempotency falls back to database
unique constraints; availability snapshots simply miss and hit the provider.
Losing Redis must never lose a booking or a taka.

**Cache rules:** availability TTL is seconds, not minutes, and the snapshot is
labelled with its age (FR-205). Fares and seat counts are never cached long
enough to become misleading. Personal data is not cached at the CDN edge.

**Rejected:** Memcached (no persistence, no data structures, no locks); caching
booking or payment state (it is authoritative data and belongs in PostgreSQL).

Recorded in [ADR-A09](decisions/ADR-A09-redis-ephemeral-state.md).

## 12. Deployment and operations

**Recommendation:** container images from GitHub Actions, Terraform for
provisioning, one application image running as API and worker plus a separate
web image, in-country primary and recovery sites.

**Gain:** one build artefact means the API and worker can never drift in
version. Terraform makes the residency boundary auditable — you can read where
data lives instead of trusting a console. Rollback is an image tag, not a
rebuild.

**Cost:** container orchestration, however light, is operational work; Terraform
state must be protected and reviewed. **Mitigation:** the smallest orchestration
that satisfies the availability target, no service mesh, and a staging
environment that mirrors production topology with a simulated provider.

**If no in-country managed platform exists (Q-15c):** containers on in-country
IaaS with self-managed PostgreSQL, automated backups and rehearsed restores.
This is a real capacity cost and is recorded in ADR-A06.

**Rejected:** Kubernetes from day one (operational burden exceeds capacity);
serverless functions (cold starts and connection limits against a relational
core); manual production changes (unrepeatable and unauditable).

## 13. Observability and testing

**Observability:** OpenTelemetry instrumentation, structured logs with
correlation and booking IDs, RED metrics for services and USE metrics for
resources, plus the audit trail. Traces and logs carry identifiers, not personal
data; PII is stripped at the source before telemetry leaves the country
(ADR-A06). A hosted backend is preferred because a small team cannot operate a
monitoring stack, subject to the residency question (Q-15a).

**Testing:** Vitest for units, Playwright for the passenger journey, Testcontainers
for PostgreSQL in integration tests. **Gain:** real database behaviour in tests
catches constraint and locking bugs that mocks hide — which matters most in the
money paths.

**Rejected:** Jest/Cypress (workable, but slower runs and a heavier browser
harness); mocked database tests for booking logic (they would pass while
double-booking).

## 14. Explicitly rejected

| Option | Reason |
| --- | --- |
| Microservices / service mesh | Distributed consistency costs with no measured scaling benefit |
| Kubernetes from day one | Operational burden exceeds a small team's capacity |
| Event sourcing as the primary model | Audit needs are met by an append-only audit log and booking events |
| NoSQL primary store | Loses transactional guarantees the domain requires |
| Storing card data | Unnecessary PCI exposure; the gateway hosts the payment page |
| Client-side JWT storage | XSS-exfiltratable; revocation is impractical |
| Screen-scraping the railway portal | Contradicts BR channel policy; legally and operationally brittle |
| Offshore hosting for confidential data | Violates NFR-604 / CON-008 |
| A message broker in front of the outbox | PostgreSQL `SKIP LOCKED` is sufficient at this volume |

## 15. Cost and licensing

All recommended components are open source or usage-priced. Recurring cost at
pilot scale is dominated by managed PostgreSQL, Redis, SMS/OTP volume, object
storage and payment-gateway fees. Exact figures require a hosting quote and are
not asserted here — inventing them would be worse than leaving them blank.

## 16. Upgrade and versioning policy

- Pin exact versions in the lockfile; upgrade deliberately, never implicitly.
- Security patches monthly; framework majors annually with a written plan.
- Database migrations are forward-only and reviewed; no destructive migration
  without a backup and a rollback note.
- Any stack change that alters an architectural boundary requires an ADR in
  `decisions/`.

## 17. Open questions affecting the stack

| ID | Question | Effect if it resolves badly |
| --- | --- | --- |
| Q-18 | Owner's primary language and framework | Whole stack may move to Java/Kotlin; architecture unchanged |
| Q-15c | Which in-country provider meets the SLA | Managed platform becomes self-managed substrate |
| Q-15a | Are logs and traces stored personal data? | Telemetry backend may have to be in-country |
| Q-06 | Web-only or native app required? | Adds a client; API already supports it |
| Q-07b | Launch instrument set | Changes enabled payment options, not the port |
| Q-17 | Team size and capacity | Decides how much infrastructure we operate |
| Q-22 | SMS and email providers | Delivery paths unproven until selected |
