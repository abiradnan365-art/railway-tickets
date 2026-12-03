# ADR-A03 — TypeScript end to end

**Status:** Accepted — owner approval 2026-12-02; conditional on Q-18
**Date:** 2026-12-01
**Scope:** Architecture

## Context

The product needs a server-rendered web client, an API with a transactional
domain, and a small team able to move across both without context switching.

## Decision

Use TypeScript throughout: Next.js for the web tier and NestJS for the API and
worker. Validation schemas are shared between client and server.

## Rationale

- One language reduces cognitive load and allows shared request/response types.
- NestJS provides module structure and dependency injection that keeps the
  monolith honest (ADR-A01).
- Next.js server rendering addresses mobile-network performance and SEO.
- The ecosystem for auth, payments and testing is mature.

## Alternatives considered

- **Java/Spring Boot + separate frontend** — strongest enterprise fit, but two
  languages and heavier operational footprint for a two-person team.
- **Go backend** — excellent runtime characteristics, fewer batteries for
  validation, ORM and admin ergonomics.
- **Python/Django** — fast to start, weaker static typing across the boundary.

## Consequences

- Runtime performance is adequate, not exceptional; hot paths must be measured.
- Type safety ends at process boundaries; runtime validation is mandatory.
- Node LTS upgrades must be scheduled deliberately.

## Related documents

- [`../TECH_STACK.md`](../TECH_STACK.md)
