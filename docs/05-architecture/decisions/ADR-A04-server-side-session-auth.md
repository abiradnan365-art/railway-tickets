# ADR-A04 — Server-side sessions, RBAC, MFA for staff

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-01
**Scope:** Architecture

## Context

Three roles exist (ADR-0004). Passengers are low-trust consumers; Operator and
Admin are high-trust staff who can affect bookings and configuration. Ticket
inventory and payment data are involved, and PDPO 2025 applies.

## Decision

1. Authentication uses server-side sessions identified by an opaque token in an
   `httpOnly`, `Secure`, `SameSite=Lax` cookie. Session state lives in Redis.
2. Passwords are hashed with Argon2id.
3. Authorisation is role-based, enforced in the API on every request. UI-side
   gating is cosmetic only.
4. Operator and Admin accounts require TOTP multi-factor authentication.
5. Sessions rotate on privilege change and are revoked server-side on logout.

## Rationale

- Opaque sessions are immediately revocable — essential for staff accounts.
- No token in browser storage means XSS cannot exfiltrate a bearer credential.
- Role checks in one enforcement point are auditable and testable.
- MFA on the two privileged roles addresses the highest-impact account takeover
  risk at negligible cost.

## Alternatives considered

- **JWT in localStorage** — rejected: replayable, hard to revoke, XSS-exposed.
- **Third-party identity provider** — viable, but introduces cross-border
  personal-data transfers that need PDPO assessment (Q-15) and reduces control
  over consent records.

## Consequences

- Redis becomes a hard dependency for authenticated traffic; it must be
  replicated and monitored.
- Session expiry policy is a product decision to ratify in Stage 2.
- Adding a fourth role requires a superseding role ADR.

## Related documents

- [`../../decisions/ADR-0004-user-role-model.md`](../../decisions/ADR-0004-user-role-model.md)
- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
