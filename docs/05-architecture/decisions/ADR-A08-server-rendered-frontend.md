# ADR-A08 — Server-rendered frontend, no credentials in the browser

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-02
**Scope:** Architecture

## Context

Passengers reach the product on mobile networks, often on low-end devices, and
the journey pages are the entry point for search traffic. The approved
requirements set a server-side search latency target (NFR-201) and WCAG 2.2 AA
accessibility (NFR-701). Auth uses server-side sessions (ADR-A04). A native
client is not required by the MVP but is not excluded (Q-06).

Two frontend shapes are viable: a single-page application that calls a JSON API
directly, or a server-rendered application that renders pages and calls the API
server-side.

## Decision

1. The frontend is server-rendered with Next.js (App Router), using React server
   components for journey and content routes and client components only where
   interaction requires them.
2. The browser never holds an API credential. Sessions travel in `httpOnly`,
   `Secure`, `SameSite` cookies and are exchanged server-side.
3. The web tier contains **no domain logic**. It renders and calls the API.
4. Provider and gateway credentials exist only in the API and worker.
5. Personal data is not cached at the CDN edge.

## Rationale

- Server rendering improves first contentful paint on slow networks and
  survives a weak device, which a large client bundle does not.
- Public journey and route pages are rendered server-side and cacheable, which
  is where search traffic lands.
- Keeping the session cookie server-side removes the standard XSS token-theft
  path.
- A separate API means a future mobile or partner client reuses domain logic
  instead of forking it.

## Alternatives considered

- **Vite + React SPA** — rejected: larger bundle on low-end devices, no
  server-side route caching, and the API must be exposed directly to the
  browser.
- **Server-rendered monolith with no separate API** — rejected: simpler to run,
  but couples rendering to domain logic, concentrates credentials in the render
  tier, and blocks a second client.
- **Static site with client-side data fetching** — rejected: journey data is
  personalised and time-sensitive; static generation would push all latency to
  the client.

## Consequences

- One more process to operate, with its own scaling and deployment.
- Server actions create a temptation to put business rules in the web tier.
  Review must reject this; the boundary is architectural, not stylistic.
- CDN caching must distinguish public content from anything session-aware. A
  misconfiguration here is a privacy incident, not a performance bug.
- If Q-18 moves the stack to another language, the rendering strategy survives
  even if the framework does not.

## Related documents

- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
- [`../TECH_STACK.md`](../TECH_STACK.md)
- [ADR-A04](ADR-A04-server-side-session-auth.md)
