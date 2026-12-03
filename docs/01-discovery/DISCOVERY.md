# Discovery — Railway Ticket Booking System

**Status:** Draft — pending owner approval
**Stage:** 1
**Date:** 2026-12-01

---

## 1. Purpose

Establish the commercially-owned inputs that every later stage depends on:
market, business model, integration posture and MVP shape. This document
records verified facts, the decisions taken, and everything still unknown.
It contains no requirements and no architecture.

## 2. Decisions taken

| ID | Decision | Value | ADR |
| --- | --- | --- | --- |
| D-01 | Target market | Bangladesh (single national market) | [ADR-0001](../decisions/ADR-0001-target-market-bangladesh.md) |
| D-02 | Currency / language | BDT; English UI first | ADR-0001 |
| D-03 | Business model | Consumer only (B2C) | [ADR-0002](../decisions/ADR-0002-consumer-only-single-route-pilot.md) |
| D-04 | MVP shape | Single-route pilot | ADR-0002 |
| D-05 | Integration posture | Aggregator / distributor API — **conditional**, see R-01 | [ADR-0003](../decisions/ADR-0003-railway-integration-posture.md) |
| D-06 | User roles | Exactly three: Passenger, Operator, Admin | [ADR-0004](../decisions/ADR-0004-user-role-model.md) |

## 3. Verified facts

Only facts that were checked directly against a source are listed here.

| ID | Fact | Source |
| --- | --- | --- |
| F-01 | Bangladesh Railway sells tickets for all intercity trains online through the **Rail Sheba** app. The Ministry of Railways warns that selling tickets through social-media accounts, groups and pages is ticket black-marketing and is being prosecuted. | <https://railway.gov.bd/> |
| F-02 | BR's authorised purchase channels are `eticket.railway.gov.bd`, the Rail Sheba app and authorised railway ticket counters. BR states it is **not liable** for loss, fraud, data misuse or account blocking arising from purchase through unauthorised websites, apps, Facebook pages, individuals or third parties, and warns users not to share passwords, OTPs or NID details. | [Dhaka Tribune, 13 Oct 2026](https://www.dhakatribune.com/bangladesh/422013/bangladesh-railway-warns-passengers-against) |
| F-03 | Tickets bought on the official portal are issued by Bangladesh Railway's **CCSRTS** (centralised reservation and ticketing system). | <https://eticket.railway.gov.bd/> |
| F-04 | The **Personal Data Protection Ordinance, 2025** (Ordinance No. 61 of 2025) was issued by the President on 6 Nov 2025 and is in force. It establishes data ownership, consent and lawful-processing duties for data controllers and processors, and covers sensitive personal data. | [bdlaws act 1574](https://bdlaws.minlaw.gov.bd/act-1574.html), [Digital Policy Alert](https://digitalpolicyalert.org/change/18756-personal-data-protection-ordinance-2025-ordinance-no-61-of-2025) |

**Reported but unverified:** a secondary source states the Ordinance was
amended in February 2026 and that the revised text was still under
parliamentary consideration in March 2026. Treat the operative text as
requiring legal confirmation (Q-11).

## 4. Integration reality check

The owner's chosen posture is an aggregator/distributor API (D-05). Nothing
found during discovery supports the assumption that such a channel exists in
Bangladesh today:

- BR's ticketing is centralised in CCSRTS and sold through BR's own channels
  (F-01, F-03).
- BR publicly disclaims third-party sales and treats social-media resale as
  black-marketing (F-01, F-02).

"Third party" in those notices is not defined, and a formally contracted
distributor is not the same thing as an unauthorised reseller. The distinction
cannot be resolved from public sources, so it is recorded as blocker **B-01**,
not as a conclusion.

| Option | Description | Assessment |
| --- | --- | --- |
| A. Contracted aggregator | Sign with an entity authorised by BR to distribute inventory | Preferred if one exists; requires commercial access we do not have |
| B. Direct BR partnership | Agreement with BR / CCSRTS operator | Highest control and margin; slowest, least likely for a pilot |
| C. Simulated provider | Build against an internal mock with a provider port | Only viable MVP path until A or B is contracted |

The architecture must not presume any of these; Stage 2 stays provider-agnostic
and Stage 3 is expected to define the port.

## 5. Regulatory and compliance constraints

- **Data protection:** PDPO 2025 applies to any entity processing personal data
  in Bangladesh (F-04). Booking flows collect identity, contact and payment
  data, so consent, retention, breach handling and cross-border transfer rules
  are in scope.
- **Ticket distribution:** BR's channel policy governs whether we may resell at
  all (F-01, F-02) — this is a commercial pre-condition, not a design choice.
- **Identity:** BR's notices reference NID, implying identity verification at
  or before travel; the exact requirement is unconfirmed (Q-10).
- **Consumer protection and payment regulation:** not researched in this stage;
  flagged as Q-12 and Q-13 rather than assumed.

## 6. Assumptions

| ID | Assumption | Status |
| --- | --- | --- |
| A-01 | The MVP ships as a responsive web application; native mobile apps are not in the MVP. | To confirm |
| A-02 | "Single route" means one origin–destination pair served by BR. | To confirm |
| A-03 | We hold funds and settle with the provider under contract. | To confirm |
| A-04 | English-only UI for the MVP, Bangla deferred. | Confirmed by owner |
| A-05 | No agency, agent or corporate-booker roles in the MVP. | Derived from D-03 |

## 7. Risks

| ID | Risk | Severity | Mitigation |
| --- | --- | --- | --- |
| R-01 | No authorised third-party distribution channel can be contracted; the aggregator model is unavailable. | Critical | Validate with BR/Ministry before Stage 3; fall back to Option C and keep the provider port |
| R-02 | Contracting and onboarding timeline is outside our control. | High | Decouple delivery from integration; simulate first |
| R-03 | PDPO 2025 non-compliance (consent, retention, transfers, breach). | High | Legal review in Stage 2/3; privacy requirements as first-class NFRs |
| R-04 | Inventory contention and last-seat races during high-demand windows. | Medium | Provider-defined holds; concurrency requirements in Stage 2 |
| R-05 | NID/identity requirements constrain the account and checkout model. | Medium | Confirm before finalising user roles |
| R-06 | Payment and refund reconciliation in BDT across multiple instruments. | Medium | Scope in Stage 2 once Q-07 is answered |

## 8. Blockers

| ID | Blocker | Blocks |
| --- | --- | --- |
| B-01 | Whether any entity is authorised to distribute BR inventory via API is unknown. | D-05 confirmation; integration requirements; Stage 3 |
| B-02 | Pilot route not selected. | MVP scope detail in Stage 2 |

## 9. Open questions

raised during Discovery. **Live status is tracked in
[`../README.md`](../README.md) §6** — this table is the Stage 1 record and is not
re-statused as questions are answered. Q-07/Q-07a and Q-08 have since been
resolved in [`../02-requirements/PAYMENT_MODEL.md`](../02-requirements/PAYMENT_MODEL.md)
(SSLCOMMERZ, ADR-A07) and Q-15 analysed in
[`../02-requirements/HOSTING_AND_RESIDENCY.md`](../02-requirements/HOSTING_AND_RESIDENCY.md).

| ID | Question | Owner |
| --- | --- | --- |
| Q-04 | Is there an authorised aggregator/distributor for BR tickets, and who operates CCSRTS? | Owner + legal |
| Q-05 | Which origin–destination pair is the pilot route? | Owner |
| Q-06 | Web-only MVP, or is a mobile app mandatory? | Owner |
| Q-07 | Which payment instruments are in scope, and who holds funds? | Owner |
| Q-08 | Whose cancellation/refund rules apply — BR's or ours? | Owner + provider |
| Q-09 | Is Bangla required at launch? | Owner |
| Q-10 | Is NID/identity verification required to book or to travel? | Provider/legal |
| Q-11 | What is the operative text and compliance deadline of PDPO 2025? | Legal |
| Q-12 | Which consumer-protection obligations apply to online ticket retail? | Legal |
| Q-13 | Which payment-service regulations apply to holding and refunding funds? | Legal |
| Q-14 | Does "Operator" mean our service-operation staff, railway/provider staff, or both? | Owner |

## 10. Non-goals for this phase

Multi-country operation, B2B/agency distribution, non-rail transport, loyalty
programmes, dynamic pricing, and native mobile apps are explicitly out of scope
until re-approved.

## 11. Exit criteria

Stage 1 is complete when the owner approves D-01 to D-05 and resolves
**B-01** and **B-02**. Until then Stage 2 can define requirements but cannot
finalise integration-dependent scope.
