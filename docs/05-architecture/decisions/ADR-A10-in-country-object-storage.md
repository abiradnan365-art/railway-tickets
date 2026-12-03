# ADR-A10 — In-country object storage for ticket artefacts

**Status:** Accepted — owner approval 2026-12-02
**Date:** 2026-12-02
**Scope:** Architecture

## Context

Confirmed bookings produce ticket documents — a PDF and a QR payload — that
must survive container restarts, be retrievable by the passenger later, and
function as evidence in a dispute. They contain personal data: name, journey,
seat, and a scannable identifier.

Confidential personal data must be stored within Bangladesh (NFR-604, CON-008),
and ticket artefacts are derived from booking data. Artefacts are written once
and never edited (FR-503, FR-504).

## Decision

1. Ticket artefacts are stored in S3-compatible object storage located in
   Bangladesh.
2. Artefacts are immutable once written; a correction produces a new artefact
   with a new identifier, and the old one is retained per the retention
   schedule.
3. Access is by short-lived pre-signed URL issued by the API after an
   authorisation check. Buckets are not public.
4. Storage is encrypted at rest; transport is TLS.
5. Lifecycle rules apply to superseded artefacts, bounded by the retention
   policy.
6. Backups of the bucket remain in-country.

## Rationale

- Artefacts outlive containers and deployments; local disk does not.
- Object storage scales without capacity planning and does not bloat database
  backups.
- Immutability matches the audit requirement: an issued ticket is evidence, not
  a document to edit.
- Pre-signed URLs keep the bucket private while avoiding streaming PDFs through
  the API.

## Alternatives considered

- **Local disk or container volume** — rejected: state tied to a host, lost on
  redeploy, and impossible to scale horizontally without shared storage.
- **Database blobs (`bytea`)** — rejected: inflates the primary database and its
  backups for data that has no transactional relationship with bookings.
- **Offshore bucket** — rejected: violates the residency requirement for
  personal data.
- **Generating the PDF on every request** — rejected: wasteful for a document
  that must remain byte-identical as evidence.

## Consequences

- Another service to secure, monitor and back up.
- Pre-signed URL expiry must exceed realistic message-open delay; an expired link
  needs a re-issue path (FR-506).
- In-country object storage availability is subject to the same provider
  capability question as the rest of the platform (Q-15c).
- If no compliant provider exists, the fallback is self-managed MinIO-class
  storage on in-country infrastructure — more operational work, same interface.

## Related documents

- [`../SYSTEM_ARCHITECTURE.md`](../SYSTEM_ARCHITECTURE.md)
- [`../TECH_STACK.md`](../TECH_STACK.md)
- [ADR-A06](ADR-A06-in-country-hosting.md)
