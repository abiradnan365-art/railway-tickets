# User Stories and Acceptance Criteria

**Status:** Approved — 2026-12-01
**Stage:** 2
**Date:** 2026-12-01

---

## Conventions

- Every story is **Must** for the MVP unless marked otherwise.
- Acceptance criteria are measurable and use Given/When/Then.
- Stories reference requirement IDs in [`REQUIREMENTS.md`](REQUIREMENTS.md).
- Criteria that cannot be settled yet reference an open question instead of a
  fabricated number.

## US-01 — Register an account

**As a** passenger **I want** to create an account **so that** I can book tickets.

Covers: FR-101, FR-102 · Status: Confirmed

- **Given** an unregistered mobile number, **when** I submit it, **then** an
  account is created in `UNVERIFIED` state and an OTP is sent within 30 s.
- **Given** a valid OTP, **when** I enter it within the validity window, **then**
  the account becomes `VERIFIED` and I am signed in.
- **Given** an expired or incorrect OTP, **then** registration is rejected and no
  verified account exists.
- **Given** a mobile number that is already registered, **then** the system
  responds with a generic message that does not disclose account existence.

## US-02 — Verify my identity with an OTP

Covers: FR-102, FR-109 · Status: Confirmed

- **Given** I request an OTP 5 times in 10 minutes, **then** further requests are
  throttled.
- **Given** 5 consecutive wrong OTPs, **then** verification is locked for a
  cooling-off period and the lock is logged.
- **Given** a delivered OTP, **then** it is single-use and invalidated on success.

## US-03 — Sign in and sign out

Covers: FR-103, FR-105 · Status: Confirmed (ADR-A04)

- **Given** valid credentials and, for staff, a valid TOTP, **then** a session is
  created and the session cookie is `httpOnly`, `Secure`, `SameSite=Lax`.
- **Given** I sign out, **then** the server-side session is revoked and the same
  cookie cannot be reused within its remaining lifetime.
- **Given** inactivity beyond the configured idle period, **then** the next request
  is rejected as unauthenticated.

## US-04 — Reset a forgotten password

Covers: FR-104 · Status: Confirmed

- **Given** a registered identifier, **when** I request a reset, **then** a
  single-use, time-limited reset token is delivered and no password is disclosed.
- **Given** a used or expired token, **then** the reset is rejected.
- **Given** a successful reset, **then** all existing sessions for that account are
  revoked.

## US-05 — Staff access is separated from passenger access

Covers: FR-107, FR-108, FR-110 · Status: Confirmed (D-06, ADR-A04)

- **Given** an Operator session, **when** it calls any Admin-only endpoint, **then**
  the API returns 403 and the attempt is audited.
- **Given** a passenger session, **when** it calls any Operator or Admin endpoint,
  **then** the API returns 403 and the attempt is audited.
- **Given** an Operator or Admin account, **when** signing in without a valid TOTP,
  **then** access is denied.

## US-06 — Search for journeys

Covers: FR-201, FR-202, FR-203, FR-207 · Status: Confirmed (D-04)

- **Given** a valid origin, destination and date on the pilot route, **then**
  results show train, times, duration, class, fare in BDT and availability.
- **Given** any result, **then** the total payable equals the sum of the stated
  fare and itemised charges.
- **Given** a request outside the pilot route, **then** the system states the route
  is not served rather than returning empty results.
- **Given** normal load, **then** p95 server response is ≤ 800 ms (NFR-201).

## US-07 — Understand why I see no journeys

Covers: FR-204, FR-205 · Status: Confirmed

- **Given** no journeys operate that day, **then** the message says so explicitly.
- **Given** the provider is unavailable, **then** the message says the service is
  temporarily unavailable and no stale availability is presented as current.
- **Given** a cached result older than the TTL, **then** it is not displayed.

## US-08 — Select seats and start a booking

Covers: FR-301, FR-303, FR-304 · Status: Confirmed

- **Given** a journey with availability, **when** I select a class and passenger
  count, **then** a hold is placed with the provider and its expiry is recorded.
- **Given** the provider declines the hold because seats are gone, **then** no
  booking is created and I am told availability changed.
- **Given** an unpaid hold, **when** the expiry passes, **then** the booking
  becomes `EXPIRED` and the seats are released.

## US-09 — Create a booking exactly once

Covers: FR-305, FR-306, FR-307, FR-309 · Status: Confirmed

- **Given** I submit the same booking request twice with the same
  `Idempotency-Key`, **then** exactly one booking exists and both responses
  return the same reference.
- **Given** two different requests for the same seat, **then** at most one
  succeeds and the other is rejected with a clear message.
- **Given** a created booking, **then** every state change appears in the event
  history with a timestamp.

## US-10 — Review before paying

Covers: FR-305 · Status: Confirmed

- **Given** a held booking, **then** the summary shows journey, passengers, fare,
  charges and the total in BDT, and the hold expiry countdown.
- **Given** the hold has expired, **then** payment is not offered.

## US-11 — Cancel a booking

Covers: FR-311, FR-312, FR-407 · Status: Confirmed — eligibility is provider-configured (Q-08)

- **Given** a confirmed booking, **when** I request cancellation, **then** the
  eligibility and any charge are shown before I confirm.
- **Given** I confirm, **then** the booking moves to `CANCELLED` and a refund is
  initiated against the original payment.
- **Given** an ineligible booking, **then** cancellation is refused with the
  provider's stated reason.
- **Given** already-cancelled booking, **then** a repeat request is idempotent and
  creates no second refund.

## US-12 — See my bookings

Covers: FR-308 · Status: Confirmed

- **Given** I am signed in, **then** I see only my own bookings, newest first.
- **Given** another passenger's booking reference, **when** I request it, **then**
  access is denied.

## US-13 — Pay for a booking

Covers: FR-401, FR-402, FR-403, FR-409 · Status: Confirmed

- **Given** a held booking, **when** I choose an enabled instrument, **then** I am
  redirected to the provider's hosted payment surface.
- **Given** a successful payment, **then** the IPN is verified against the
  provider's validation API and the returned amount and currency match our
  record before any state change, and a receipt is issued.
- **Given** an IPN that fails validation, or whose amount differs from the
  booking, **then** it is rejected, logged and changes nothing.

## US-14 — Survive duplicated or replayed callbacks

Covers: FR-404, NFR-402 · Status: Confirmed

- **Given** the same callback delivered three times, **then** the booking and ledger
  end in the same state as after one delivery.
- **Given** callbacks delivered out of order, **then** the final state matches the
  true payment outcome.
- **Given** a callback for an unknown reference, **then** it is quarantined and
  surfaced to Operators rather than silently discarded.

## US-15 — Handle a failed payment

Covers: FR-405, FR-406 · Status: Confirmed

- **Given** a failed payment, **then** the booking shows `AWAITING_PAYMENT` until
  the hold expires, allowing a retry.
- **Given** payment succeeded but fulfilment failed, **then** the passenger is
  refunded automatically and the booking is `FAILED` with the refund visible.
- **Given** an automatic refund, **then** no Operator action is required to
  initiate it.

## US-16 — Track a refund

Covers: FR-408, FR-410 · Status: Confirmed

- **Given** a refund has been initiated, **then** the booking shows its status and
  amount in BDT.
- **Given** the provider settlement report, **then** reconciled refunds show zero
  unexplained difference.

## US-17 — Receive my ticket

Covers: FR-501, FR-502, FR-503, FR-504, FR-505 · Status: Confirmed

- **Given** a `CONFIRMED` booking, **then** a ticket is generated and delivered by
  email within 60 s and an SMS link within 120 s.
- **Given** a booking not yet confirmed, **then** no ticket exists.
- **Given** a delivered ticket, **then** it contains journey, passenger, reference
  and a scannable code, and remains downloadable.
- **Given** a ticket re-send request, **then** the same ticket is re-delivered and
  the booking state is unchanged.

## US-18 — Notifications survive failure

Covers: FR-603, FR-604 · Status: Confirmed

- **Given** the email provider is down, **then** the message stays in the outbox
  and is retried with backoff.
- **Given** retries are exhausted, **then** the failure is visible to Operators and
  manually retryable.
- **Given** a successful send, **then** exactly one message is delivered per event.

## US-19 — Support a passenger

**As an** Operator **I want** to find and inspect a booking **so that** I can
resolve a problem.

Covers: FR-701, FR-702, FR-705 · Status: Confirmed

- **Given** a booking reference, mobile number or email, **then** matching bookings
  are returned within 2 s.
- **Given** a booking, **then** I see passengers, payment state, ticket state and
  full event history.
- **Given** I add a support note, **then** it is stored with my identity and
  timestamp and is not visible to the passenger.

## US-20 — Recover a failed fulfilment

Covers: FR-703, FR-704, FR-707 · Status: Confirmed

- **Given** a failed fulfilment, **when** I retry it, **then** the retry is
  idempotent and the booking reaches a terminal state.
- **Given** I am an Operator, **when** I attempt to change a fare or cancel a
  booking directly, **then** the action is refused.
- **Given** a catalogue refresh, **then** the mirror updates and the action is
  audited.

## US-21 — Administer roles

Covers: FR-801, FR-802, FR-804, FR-805, FR-806 · Status: Confirmed (D-06)

- **Given** I am an Admin, **when** I assign the Operator role, **then** access
  changes on the target user's next request.
- **Given** I revoke a role, **then** that user's privileged sessions are
  terminated.
- **Given** any role or configuration change, **then** an audit entry records
  actor, target, before and after.
- **Given** an audit entry, **then** no role, including Admin, can delete it.

## US-22 — Exercise my privacy rights

Covers: FR-901, FR-902, FR-903, FR-904 · Status: Confirmed

- **Given** I have not consented to non-contractual processing, **then** that
  processing does not occur.
- **Given** I withdraw consent, **then** future non-contractual processing stops
  and the withdrawal is recorded.
- **Given** I request an export, **then** I receive my personal data in a readable
  format.
- **Given** I request deletion, **then** data without a retention obligation is
  removed or irreversibly anonymised, and retained data is disclosed as retained.

## Coverage check

| Requirement group | Stories |
| --- | --- |
| Identity 3.1 | US-01 … US-05 |
| Search 3.2 | US-06, US-07 |
| Booking 3.3 | US-08 … US-12 |
| Payment 3.4 | US-13 … US-16 |
| Ticketing 3.5 | US-17 |
| Notifications 3.6 | US-18 |
| Operator 3.7 | US-19, US-20 |
| Admin 3.8 | US-21 |
| Compliance 3.9 | US-22 |

Coverage is **not** complete. 19 of the 76 requirements are not cited by any
story: one is retired (FR-807) and 18 are active, eight of them `Must`. The full
breakdown, with a verdict per requirement, is in
[`CONFORMANCE_AUDIT.md`](CONFORMANCE_AUDIT.md) §5.1.

This section previously claimed that every `Must` requirement was covered. That
was wrong. It is corrected here rather than quietly removed, because release
criterion 1 depends on it being true.

FR-109 and FR-205 are covered inside US-02 and US-07 respectively.
