# Payment Model — Providers, Instruments, Custody, Refunds

**Status:** Approved — direction accepted 2026-12-01; provider selection open (Q-07a)
**Stage:** 2
**Answers:** Q-07 (payment approach), Q-08 (refund responsibility)
**Date:** 2026-12-01

---

## 1. Verified facts

| ID | Fact | Source |
| --- | --- | --- |
| P-01 | Payment service providers (PSPs) and payment system operators (PSOs) are licensed and supervised by Bangladesh Bank's Payment Systems Department. The statutory basis is the Payment and Settlement Systems Act, 2024, with procedural rules from the Bangladesh Payment and Settlement Systems Regulations, 2014. | [Bangladesh Bank PSO/PSP approval procedure (PDF)](https://www.bb.org.bd/aboutus/regulationguideline/psd/pso_psp_03022019.pdf), [LegalSeba summary](https://legalseba.com/bd-licenses/how-to-obtain-a-pso-and-psp-license-in-bangladesh/) |
| P-02 | SSLCOMMERZ is a Bangladeshi payment gateway aggregator; it was granted a PSO licence by Bangladesh Bank in December 2022 and supports cards, bKash, Nagad, internet banking and EMI through one integration. | [Reservationhub integration note](https://www.reservationhub.net/integrations/sslcommerz), [SSLCOMMERZ pricing](https://sslcommerz.com/pricing/) |
| P-03 | Direct merchant integrations with bKash and Nagad exist and are an alternative to using an aggregator. | [BengalTech integration guide](https://bengaltechbd.com/blog/payment-gateway-integration-guide-bangladesh), [eomsbd](https://eomsbd.com/ecommerce-system/payment-gateway-integration) |
| P-04 | SSLCOMMERZ exposes: a hosted redirect initiation endpoint returning a `GatewayPageURL`; an unsigned HTTP `POST` IPN that must be re-validated server-side via the Transaction Validation API; a refund API keyed on `bank_tran_id` with a `refund_trans_id`; a Transaction Query API; and a Query Refund Status API. `currency` is a mandatory 3-letter code and non-BDT amounts are converted to BDT. | [SSLCOMMERZ developer documentation](https://developer.sslcommerz.com/doc/v4/) |
| P-05 | Live SSLCOMMERZ API calls require the caller's public IP to be registered with SSLCOMMERZ. Sandbox and live use separate stores, credentials and hosts. | [SSLCOMMERZ developer documentation](https://developer.sslcommerz.com/doc/v4/) |

These are secondary and vendor sources. Licence status, fees and instrument
coverage must be confirmed directly with the provider and with legal counsel
before any contract is signed.

## 2. Instruments in scope

| Instrument | Relevance | Notes |
| --- | --- | --- |
| Mobile financial services (bKash, Nagad, Rocket) | Primary for Bangladeshi consumers | Account-based; refunds return to the wallet |
| Debit/credit cards (Visa, Mastercard) | Secondary | Requires acquirer/PSP; no card data may reach us |
| Internet banking | Optional | Offered by aggregators |
| Cash | Excluded | No cash handling in a digital pilot |

Instrument choice is the owner's commercial decision; the architecture treats
all instruments identically through the payment port.

## 3. Integration models

| Model | Description | Pros | Cons |
| --- | --- | --- | --- |
| **A. Aggregator PSP** | One contract with a licensed aggregator covering cards and MFS | Single integration, one settlement report, fast to market | Higher per-transaction cost, less control, dependency on the aggregator's uptime |
| **B. Direct MFS merchants** | Separate merchant accounts with each MFS provider | Lower fees, direct support | N integrations, N reconciliations, slower onboarding |
| **C. Hybrid** | Aggregator first, direct MFS added for the highest-volume instrument | Optimises cost after volume is known | Two settlement streams to reconcile |

## 4. Custody models

Custody is the decisive question, not the integration.

| Model | Description | Licensing implication |
| --- | --- | --- |
| **M1 — Merchant of record** | We sell the ticket, the passenger pays us, we remit the provider's share | Standard merchant activity; no PSP licence expected, to be confirmed by counsel |
| **M2 — Facilitator** | We collect on behalf of the railway and pass funds through | May constitute a payment service; likely PSP licensing territory |
| **M3 — Holding customer funds** | Balances held before fulfilment, wallet-style | Strongly likely to require licensing and safeguarding; out of scope |

**Recommendation: M1.** We contract with the distributor, buy at wholesale and
sell at retail. This keeps us a merchant, not a payment institution, and gives
a clean refund story. M2 and M3 are not recommended for the pilot.

## 5. Approved direction and selected gateway

The owner approved this **direction** on 2026-12-01, and on the same day
selected **SSLCOMMERZ** as the gateway. Launch instruments (Q-07b) remain open.

1. **Model A + M1** — a licensed aggregator PSP, hosted payment surface, we are
   merchant of record. Gateway: **SSLCOMMERZ** (ADR-A07).
2. Two adapters behind the payment port: `SslcommerzAdapter` for production,
   `SimulatedPaymentAdapter` for development.
3. No card data, no stored instruments, no balances.
4. Reconciliation from the aggregator's settlement report into our ledger.
5. Re-evaluate direct MFS (Model C) only when transaction volume makes the fee
   difference material.

**Still blocking execution:** the model cannot be implemented live while B-01 is
open. If no distributor can be contracted, M1 has nothing to resell and no real
payment may be collected (release criterion 10).

### 5.1 What the gateway contract requires of us

| Requirement | Consequence |
| --- | --- |
| IPN is an unsigned POST | Never trust it; re-validate via the Transaction Validation API before any state change (FR-403) |
| Validation returns `amount` and `currency` | Compare to our recorded `tran_id` values; mismatch is treated as fraud (NFR-403) |
| Refunds are keyed on `bank_tran_id` | Persist `bank_tran_id` at validation time, not only our `tran_id` |
| Validation response contains `card_no`, `card_brand` | Discard at the adapter boundary; never persist or log (FR-411) |
| `store_passwd` travels in the request query string | Redact URLs from logs, traces and error reports |
| Live calls require a registered public IP | Production egress must be a fixed address — a direct constraint on ADR-A06 |
| Sandbox and live are fully separate | Separate credentials per environment; staging never holds live keys |

## 6. Refund responsibility model (Q-08)

### 6.1 Principle

The provider owns **eligibility**; we own the **passenger experience and the
money movement**. We never invent eligibility rules and we never promise a
refund the provider will not honour.

### 6.2 Responsibility split

| Activity | Provider | Us | Passenger |
| --- | --- | --- | --- |
| Define cancellation windows and charges | **R** | I | I |
| Display eligibility before confirmation | C | **R** | I |
| Approve cancellation with provider | **R** | C | I |
| Initiate refund to original instrument | I | **R** | I |
| Absorb provider cancellation charges | **R** | C | **R** where provider rules say so |
| Refund on our own failure (no ticket, no seat) | I | **R** | I |
| Show refund status and timeline | I | **R** | C |

**R** = responsible, **C** = consulted, **I** = informed.

### 6.3 Rules we propose

| ID | Rule | Status |
| --- | --- | --- |
| RR-01 | Refunds always return to the original instrument. | Confirmed |
| RR-02 | Provider cancellation charges are passed through at cost and itemised before confirmation. | Confirmed |
| RR-03 | Where the provider's policy is unavailable, the booking is not cancellable in-product and the passenger is routed to support. | Confirmed |
| RR-04 | If we fail to deliver a confirmed ticket, we refund in full regardless of provider policy, and pursue the provider separately. | Confirmed |
| RR-05 | Refund initiation happens automatically on eligibility; no manual step is required. | Confirmed |
| RR-06 | The passenger is told an expected settlement window that comes from the payment provider, not invented by us. | Confirmed |
| RR-07 | We do not offer goodwill credits or partial refunds in the MVP. | Confirmed |

### 6.4 What this deliberately does not do

It does not state BR's cancellation policy, refund percentages, cut-off times or
settlement periods, because none of that has been verified. Those are inputs
from the provider agreement (B-01) and must be configured, not hard-coded.

## 7. Risks

| ID | Risk | Mitigation |
| --- | --- | --- |
| P-R1 | Taking money before a fulfilment contract exists | No live payments until B-01 is resolved and release criterion 10 is met |
| P-R2 | Aggregator outage blocks all sales | Status page monitoring, retry, clear user messaging; MFS direct as future fallback |
| P-R3 | Refund settlement slower than the passenger expects | Show provider-supplied timelines; never promise a date we do not control |
| P-R4 | Chargebacks and disputes | Retain provider payloads, ticket evidence and audit trail |
| P-R5 | Regulatory reclassification of the model | Legal opinion before contract; keep custody model documented |

## 8. Open questions

| ID | Question | Status |
| --- | --- | --- |
| Q-07a | Which PSP/aggregator is selected, and on what commercial terms? | **Resolved** — SSLCOMMERZ (ADR-A07); commercial terms still to be contracted |
| Q-07b | Which instruments must be enabled at launch? | Open |
| Q-19 | Are we confirmed as merchant of record (M1) in the distributor contract? | Open |
| Q-08 | Is the refund responsibility split in §6.2 accepted? | **Accepted 2026-12-01** |

## Sources

- Bangladesh Bank, PSO/PSP approval procedure — <https://www.bb.org.bd/aboutus/regulationguideline/psd/pso_psp_03022019.pdf>
- LegalSeba, PSO and PSP licensing — <https://legalseba.com/bd-licenses/how-to-obtain-a-pso-and-psp-license-in-bangladesh/>
- Reservationhub, SSLCOMMERZ integration — <https://www.reservationhub.net/integrations/sslcommerz>
- SSLCOMMERZ pricing — <https://sslcommerz.com/pricing/>
- BengalTech, bKash/Nagad/SSLCOMMERZ — <https://bengaltechbd.com/blog/payment-gateway-integration-guide-bangladesh>
