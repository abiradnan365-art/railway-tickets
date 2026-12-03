# ADR-A07 — SSLCOMMERZ as the payment gateway

**Status:** Accepted — owner decision, 2026-12-01
**Scope:** Architecture
**Related:** ADR-A05 (provider ports), `02-requirements/PAYMENT_MODEL.md`

## Context

The owner approved the payment direction on 2026-12-01: a licensed aggregator
payment service provider with us as merchant of record (Model A + M1). The
gateway must settle in BDT, cover the instruments a Bangladeshi consumer
actually uses (mobile financial services and cards), and keep card data out of
our systems.

The owner then selected **SSLCOMMERZ** as the gateway. This record captures that
decision and the integration contract it implies.

## Decision

SSLCOMMERZ is the sole payment gateway for the MVP, behind our own payment
port. It is an implementation detail of that port, never a domain dependency.

Integration shape, taken from SSLCOMMERZ's published API documentation:

1. **Hosted redirect.** We `POST` the order to
   `https://securepay.sslcommerz.com/gwprocess/v4/api.php` with `store_id`,
   `store_passwd`, `total_amount`, `currency=BDT`, `tran_id`, and
   `success_url` / `fail_url` / `cancel_url` / `ipn_url`. The response carries a
   `GatewayPageURL`; the passenger pays on SSLCOMMERZ's surface.
2. **IPN is not trusted on receipt.** SSLCOMMERZ sends an unsigned HTTP `POST`
   to our IPN listener. We treat it as a hint only and re-validate server-side
   against `validationserverAPI.php` using `val_id`, store credentials and the
   expected amount before any state change.
3. **Amount verification is mandatory.** The validated `amount` and `currency`
   must equal what we recorded for the `tran_id`; a mismatch is a fraud signal,
   not a rounding issue.
4. **Refunds** are initiated through
   `merchantTransIDvalidationAPI.php` with `bank_tran_id`, a unique
   `refund_trans_id`, `refund_amount` and `refund_remarks`. Refunds are keyed on
   the bank transaction ID, not our `tran_id`, so we must persist
   `bank_tran_id` from validation.
5. **Reconciliation and recovery** use the Transaction Query API (by session or
   `tran_id`) and the Query Refund Status API, so a lost IPN never loses a
   payment.
6. **No card data.** The validation response includes `card_no`, `card_brand`
   and related fields. These are discarded at the adapter boundary and never
   persisted, logged or traced.
7. **Sandbox and live are separate stores**, with separate store IDs and hosts.
   Sandbox credentials are used for development and staging; staging never
   holds live credentials.

## Rationale

- One contract covers cards, bKash, Nagad, internet banking and EMI, against
  five or more direct integrations for the same coverage.
- Hosted payment surface keeps us in PCI SAQ-A scope: card data never touches
  our code.
- Validation-API-based verification is stronger than trusting an unsigned
  callback, and gives us `risk_level` / `risk_title` signals for free.
- The port means a future switch to direct MFS merchants, or to another
  aggregator, is one adapter, not a rewrite.

## Consequences

- **Static egress IP required.** Live API calls require a public IP registered
  with SSLCOMMERZ. Production egress must therefore be a fixed address, which
  constrains the hosting choice in ADR-A06 (no ephemeral NAT).
- **Credentials travel in query strings** on validation and refund calls.
  Request URLs must be redacted from logs, traces and error reports; only the
  `tran_id` may be logged.
- **Single provider dependency.** A gateway outage stops all sales. Mitigation
  is honest messaging and monitoring, not a second gateway in the MVP.
- **Unsigned IPN changes the threat model**: replay protection rests on
  idempotent state transitions plus validation, not on signature verification.
- Onboarding requires a merchant agreement and business documentation; the fee
  schedule, settlement cycle and refund SLA are commercial terms we do not yet
  have.

## Alternatives considered

- **Direct MFS merchant accounts (bKash, Nagad, Rocket) plus a card acquirer** —
  lower fees per transaction, but four or more integrations, four
  reconciliations and slower onboarding. Retained as a later optimisation;
  the port keeps the option open.
- **Another aggregator** — not evaluated against a documented comparison. The
  selection is the owner's commercial decision; this ADR records it and does
  not claim SSLCOMMERZ is superior on merit.

## Not decided by this record

Which instruments are enabled at launch (Q-07b), the fee schedule, settlement
cycle, refund turnaround, and whether IPN retries are guaranteed. These are
commercial and contractual facts, and must come from the merchant agreement.

## Sources

- SSLCOMMERZ developer documentation (initiation, IPN, validation, refund,
  transaction query) — <https://developer.sslcommerz.com/doc/v4/>
- SSLCOMMERZ sandbox environment — <https://sandbox.sslcommerz.com>
