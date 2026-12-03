# ADR-A05 — External systems behind owned provider ports

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-01
**Scope:** Architecture

## Context

Two external systems are load-bearing: the railway distributor (uncontracted,
B-01) and the payment provider (undetermined, Q-07). Both may change, and one
may not exist at all during development.

## Decision

Define two internal interfaces — **Inventory/Fulfilment port** and **Payment
port** — expressed in our own domain language. Each provider is an adapter
implementing one of them. Domain modules depend only on the ports. A simulated
implementation of each port ships with the product and is used in development
and staging.

Adapters own: authentication, retries, timeouts, mapping, error translation and
payload retention. They never expose provider identifiers or error codes to the
domain.

## Rationale

- The distributor decision can resolve without touching domain code.
- Provider-specific quirks stay in one place and are testable in isolation.
- A simulation makes end-to-end tests possible before any contract exists.
- Swapping a PSP becomes a configuration and adapter change.

## Alternatives considered

- **Direct calls from domain modules** — rejected: couples the domain to an
  unknown supplier and blocks testing.
- **Screen-scraping the public portal** — rejected: contradicts BR channel
  policy, creates legal exposure and is brittle.

## Consequences

- The ports must be designed from domain needs, not from a provider's shape.
- Adapter contract tests are required; simulations must stay behaviourally
  faithful for expiry, failure and duplicate events.
- Provider-specific constraints remain unknown until a contract exists and are
  tracked as assumptions.

## Related documents

- [`../../decisions/ADR-0003-railway-integration-posture.md`](../../decisions/ADR-0003-railway-integration-posture.md)
- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
