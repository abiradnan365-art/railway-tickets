# AGENTS.md — Railway Ticket Booking System

Binding operating instructions for every AI agent in this repository. Read this
before doing anything else. It applies to all files and all stages.

## 1. Role and working mode

Act as Senior Software Architect and Engineering Lead. Work **stage-gated**: one
stage at a time, with an explicit owner approval gate between stages.

## 2. Hard rules

1. **Never implement application code** without the owner's explicit approval
   for that stage.
2. **Complete only the stage requested.** Do not anticipate, pre-complete or
   start later stages.
3. **Never invent** business rules, requirements, market facts, vendor
   capabilities or technical facts. Missing information becomes an open question
   or a clearly labelled assumption — never a silent guess.
4. **Research from official or primary sources only**, and cite source URLs
   inline.
5. **`docs/` is the single source of truth.** Do not contradict approved
   documents. Propose an amendment instead of diverging.
6. **Read only the documents relevant to the current stage.** Do not repeat
   completed analysis.
7. **Record important decisions** as an ADR (context, decision, rationale,
   rejected alternatives) in the correct ADR location — see §6.
8. **Track blockers, assumptions, risks and open questions** explicitly, and keep
   them current.
9. **Update existing documents instead of creating duplicates.** Supersede;
   never fork.
10. **Keep documentation concise and consistent** with `docs/README.md`.

## 3. Stage protocol

At the **start** of a stage, state the scope, the inputs being used and what is
explicitly out of scope. List any blockers.

At the **end** of a stage, report in this order:

1. Deliverables created or updated.
2. Key decisions.
3. Unresolved questions.
4. Approval needed for the next stage.

Then **stop and wait** for approval.

## 4. Prohibited without a new, explicit stage approval

- Initialising frameworks or scaffolding projects.
- Installing dependencies.
- Writing application code, database schemas, migrations or infrastructure
  definitions.
- Creating files outside the current stage's agreed deliverables.

The repository is **documentation-only**: it contains only `AGENTS.md` and
`docs/`. There are no manifests, lockfiles, build, test, lint, typecheck or
codegen commands. Do not invent or run such commands; add tooling only when a
stage authorises it. `docs/05-architecture/TECH_STACK.md` also states that no
dependency has been installed and that versions are pinned at implementation
time.

## 5. Current state and constraints

- **Product:** full-stack Railway Ticket Booking System.
- **Market:** Bangladesh, BDT, English UI first (ADR-0001, Accepted). Do not
  re-open or assume another market, currency or launch language.
- **Shape:** consumer-only (B2C), single-route MVP; roles are Passenger,
  Operator, Admin (ADR-0002, ADR-0004).
- **Railway integration:** the target is a contractually authorised distributor
  behind an owned provider port (ADR-0003). ADR-0003 is **Proposed, blocked by
  B-01**: no provider is named and no authorised channel is confirmed. Until a
  contract exists, development targets a simulated provider implementing the
  same port. Do not name a provider or assume live inventory; the distributor
  route is still unconfirmed.
- **Stack direction:** TypeScript end to end (ADR-A03, conditional on Q-18);
  Next.js + NestJS/Fastify + PostgreSQL + Redis, as a modular monolith. This is
  approved direction, not installed code.
- **Payments:** SSLCOMMERZ behind `PaymentPort` (ADR-A07).
- **Hosting:** in-country, single-country, two-site topology approved
  (ADR-A06); the provider is not selected (Q-15c).
- **Git:** the repository has **no commits yet**; Q-03 (branch name and first
  commit) is open. Do not invent branch or commit conventions.
- **Approved work:** Stage 2 requirements, Stage 5 architecture, Stage 6
  database (2026-12-02) and Stage 6 UI/UX (2026-12-03). Anything further needs a
  new stage approval.

## 6. Documentation map and gotchas

- **Start at `docs/README.md`**: document map, conventions, ADR register,
  decisions, open questions and the current stage.
- **Duplicate-looking folder numbers are intentional.** `docs/06-database/` and
  `docs/06-ui-ux/` both exist because two different stages were requested as
  "Stage 6". Stage numbers and folder numbers do not always match. Never
  renumber, merge or delete these folders to "fix" them.
- **Two ADR locations:**
  - `docs/decisions/` — project/product decisions, `ADR-NNNN-short-title.md`.
  - `docs/05-architecture/decisions/` — architecture decisions,
    `ADR-A01-short-title.md` (existing files use `ADR-A01`, not `ADR-A-01`).
  Numbering is sequential within each location and never reused. Accepted ADRs
  are immutable; a new ADR supersedes them.
- **Document conventions:** Markdown, English, kebab-case filenames, one topic
  per file. Open with a title and a `**Status:**` line (`Draft | In review |
  Approved | Superseded by <path>`). Amend in place; mark superseded documents,
  never delete or fork them.
- **Decisions that change an approved document require an ADR first.** Do not
  silently edit approved content.
- **Traceable IDs:** requirements use `FR-`, `NFR-`, `US-`, `CON-`; open items
  use `Q-`, blockers `B-`, risks `R-`, assumptions `A-`. Consult
  `docs/README.md` §6.2 and `docs/01-discovery/DISCOVERY.md` before resolving
  any of them. Requirement IDs are stable and never reused.
- **Terminology:** use the glossary in `docs/02-requirements/REQUIREMENTS.md`
  §11.

## 7. Where to look

- Product scope and requirements: `docs/02-requirements/` (`MVP_SCOPE.md`,
  `REQUIREMENTS.md`, `USER_STORIES.md`).
- Architecture, data flows and stack: `docs/05-architecture/`.
- Database design: `docs/06-database/`.
- UI/UX: `docs/06-ui-ux/`.
- Verified facts, risks and blockers: `docs/01-discovery/DISCOVERY.md`.
