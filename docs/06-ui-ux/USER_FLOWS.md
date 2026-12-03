# User Flows — Railway Ticket Booking System

**Status:** Approved — 2026-12-03
**Stage:** 6 (UI/UX Design)
**Date:** 2026-12-03
**Scope:** Passenger, Operator and Admin experiences for the MVP. No frontend
components are implemented in this stage.

---

## 1. Scope and basis

### 1.1 Inputs

| Input | Used for |
| --- | --- |
| [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md) | FR-101…FR-908, NFR-201…NFR-707, BR-001…BR-007, CON-001…CON-011 |
| [`../02-requirements/USER_STORIES.md`](../02-requirements/USER_STORIES.md) | US-01…US-22 acceptance criteria |
| [`../02-requirements/MVP_SCOPE.md`](../02-requirements/MVP_SCOPE.md) | Must/Should boundaries, exclusions |
| [`../05-architecture/SYSTEM_ARCHITECTURE.md`](../05-architecture/SYSTEM_ARCHITECTURE.md) | Module boundaries, hosted payment posture, roles |
| [`../06-database/DATABASE_SCHEMA.md`](../06-database/DATABASE_SCHEMA.md) | Booking, cancellation and refund states the UI must render |
| [`../06-database/TRANSACTION_DESIGN.md`](../06-database/TRANSACTION_DESIGN.md) | Hold expiry, payment verification, idempotency, failure modes |
| [`../05-architecture/decisions/ADR-A07-sslcommerz-payment-gateway.md`](../05-architecture/decisions/ADR-A07-sslcommerz-payment-gateway.md) | Redirect to a hosted payment surface; IPN is not proof |

### 1.2 In scope

- Sitemap, navigation model and route map.
- End-to-end passenger journeys and the two staff journeys.
- Decision points, failure branches and terminal states.
- Traceability from each screen or step to an approved requirement.

### 1.3 Out of scope

- Visual design files, frontend components, CSS, HTML, JavaScript.
- API contracts and payload shapes (a later stage).
- Copywriting beyond representative labels and state messages.
- Analytics instrumentation.

### 1.4 Design-shaping blockers

| ID | Effect on these flows |
| --- | --- |
| **Q-20** | Seat-level selection is unconfirmed. Every selection screen has a **seat-map mode** and a **class-only mode**; the mode is configuration, not a UI guess. |
| **Q-10** | The passenger field set is provider-defined. The form is rendered from a field schema; no NID, passport or date-of-birth field is hardcoded. |
| **Q-14** | Operator scope is open. The UI exposes only the actions FR-701…FR-707 already grant; anything broader waits for the decision. |
| **B-01** | The provider is unconfirmed. All provider-derived content (availability, holds, cancellation eligibility) is designed to fail visibly, never to be faked. |
| **Q-19** | Whether a service fee exists, and its amount, is unresolved. The fare breakdown supports an itemised charge line but does not invent one. |
| **Q-22** | SMS and email vendors are unchosen; delivery states are vendor-neutral. |

### 1.5 Stage numbering

Stage 6 was requested twice with different subjects — database engineering
(approved 2026-12-02) and this UI/UX design. Both folders carry `06` because
both were requested as Stage 6; the README records the repetition the same way
it records the Stage 4 repetition.

---

## 2. Actors and permissions

| Actor | Can | Cannot |
| --- | --- | --- |
| **Passenger** | Register, search, book, pay, view/download tickets, cancel eligible bookings, manage profile and privacy requests | See another passenger's booking; reach staff routes |
| **Operator** | Look up bookings, inspect payment/ticket/event history, retry failed fulfilment or notification, add an internal note, refresh catalogue (Should) | Change fares, availability, confirmed bookings, roles or configuration |
| **Admin** | Create/disable accounts, assign/revoke roles, change non-secret configuration, search the audit log | Delete audit entries; bypass the audit trail |

Authorisation is enforced by the API. The UI hides what a role cannot do, but a
hidden control is **not** the control — a direct URL to a forbidden route
renders the access-denied state, and the attempt is audited.

---

## 3. Sitemap and navigation

### 3.1 Route map

Routes are proposed information architecture, not API contracts.

| Route | Screen | Access | Priority | Requirements |
| --- | --- | --- | --- | --- |
| `/` | Home and search | Public | Must | FR-201, FR-207 |
| `/search` | Results | Public | Must | FR-202…FR-205 |
| `/journeys/:serviceId` | Journey detail | Public | Should | FR-206 |
| `/sign-in` | Sign in | Public | Must | FR-103, FR-108 |
| `/register` | Create account | Public | Must | FR-101, FR-102 |
| `/verify` | OTP verification | Public | Must | FR-102, FR-109 |
| `/forgot-password` | Request reset | Public | Must | FR-104 |
| `/reset-password` | Set new password | Public | Must | FR-104 |
| `/book/:serviceId/select` | Class and seat selection | Passenger | Must | FR-301, FR-303 |
| `/book/:bookingId/passengers` | Passenger details | Passenger | Must | FR-302 |
| `/book/:bookingId/review` | Review and pay | Passenger | Must | FR-305 |
| `/payment/return` | Payment verification | Passenger | Must | FR-402, FR-403 |
| `/bookings/:reference/confirmation` | Confirmation and ticket | Passenger | Must | FR-307, FR-501…FR-504 |
| `/bookings` | My bookings | Passenger | Must | FR-308 |
| `/bookings/:reference` | Booking detail | Passenger | Must | FR-308, FR-309, FR-408 |
| `/bookings/:reference/cancel` | Cancellation quote | Passenger | Must | FR-311, FR-312 |
| `/bookings/:reference/ticket` | Ticket view | Passenger | Must | FR-503, FR-505 |
| `/profile` | Profile and privacy | Passenger | Should | FR-106, FR-901…FR-903 |
| `/ops/bookings` | Booking lookup | Operator | Must | FR-701 |
| `/ops/bookings/:reference` | Booking detail | Operator | Must | FR-702, FR-703, FR-705 |
| `/ops/notifications` | Failed notifications | Operator | Should | FR-604 |
| `/ops/catalogue` | Catalogue sync status | Operator | Should | FR-704 |
| `/admin/accounts` | Account management | Admin | Must | FR-801 |
| `/admin/roles` | Role management | Admin | Must | FR-802 |
| `/admin/config` | Configuration | Admin | Should | FR-803 |
| `/admin/audit` | Audit log | Admin | Must | FR-804…FR-806 |
| `/admin/reconciliation` | Reconciliation | Admin | Should | FR-410 |

### 3.2 Sitemap

```mermaid
flowchart TB
    subgraph PUB["Public and passenger"]
        HOME["/ Home and search"]
        RES["/search Results"]
        DET["/journeys/:id Journey detail"]
        AUTH["/sign-in /register /verify /forgot-password"]
        SELECT["/book/:id/select Class and seats"]
        PAX["/book/:id/passengers Passenger details"]
        REVIEW["/book/:id/review Review and pay"]
        RET["/payment/return Verify payment"]
        CONF["/bookings/:ref/confirmation Confirmed"]
        LIST["/bookings My bookings"]
        BOOK["/bookings/:ref Booking detail"]
        CANCEL["/bookings/:ref/cancel Cancellation"]
        TICKET["/bookings/:ref/ticket Ticket"]
        PROFILE["/profile Profile and privacy"]
    end

    subgraph OPS["Operator"]
        OLOOK["/ops/bookings Lookup"]
        OBOOK["/ops/bookings/:ref Detail"]
        ONOTIF["/ops/notifications Failures"]
        OCAT["/ops/catalogue Sync status"]
    end

    subgraph ADM["Admin"]
        AACCT["/admin/accounts Accounts"]
        AROLE["/admin/roles Roles"]
        ACONF["/admin/config Configuration"]
        AAUDIT["/admin/audit Audit log"]
        ARECON["/admin/reconciliation Reconciliation"]
    end

    HOME --> RES --> DET --> SELECT --> PAX --> REVIEW --> RET --> CONF
    AUTH --> HOME
    CONF --> LIST --> BOOK
    BOOK --> CANCEL
    BOOK --> TICKET
    PROFILE --> LIST
    OLOOK --> OBOOK
    OBOOK --> ONOTIF
    OCAT --> OBOOK
    AACCT --> AROLE
    AACCT --> ACONF
    AACCT --> AAUDIT
    AAUDIT --> ARECON
```

### 3.3 Navigation model

| Context | Desktop | Mobile |
| --- | --- | --- |
| Public, signed out | Header: logo, **Search**, **Sign in**, **Create account** | Header with menu; primary **Search** action |
| Passenger, signed in | Header: logo, **Search**, **My bookings**, account menu (Profile, Sign out) | Header plus bottom bar: **Search**, **Bookings**, **Profile** |
| Checkout | Minimal header: logo, current step, **Cancel and return**; no global navigation | Same, compact |
| Operator | Left sidebar: Bookings, Notifications, Catalogue; role badge in header | Collapsible sidebar; same items |
| Admin | Left sidebar: Accounts, Roles, Configuration, Audit, Reconciliation; role badge | Collapsible sidebar; same items |

Rules:

- The checkout shell removes global navigation deliberately: leaving mid-payment
  is a real action that must be explicit, not an accidental tab tap.
- At most one `h1` per page; the current section is marked `aria-current="page"`.
- Staff areas never appear in passenger navigation, and passenger areas never
  appear in staff navigation.
- The mobile bottom bar is hidden during checkout and on staff routes.

---

## 4. Journey catalogue

| # | Journey | Actor | Starts | Ends | Requirements |
| --- | --- | --- | --- | --- | --- |
| J1 | Search for a journey | Passenger | Home | Results or explained empty state | FR-201, FR-202, FR-204, FR-205, FR-207 |
| J2 | Inspect a journey | Passenger | Results | Journey detail | FR-206 |
| J3 | Select class and seats, acquire hold | Passenger | Journey detail | Held booking | FR-301, FR-303, FR-304 |
| J4 | Enter passenger details | Passenger | Held booking | Reviewable booking | FR-302 |
| J5 | Review and pay | Passenger | Review | Hosted payment or retry | FR-305, FR-401, FR-402 |
| J6 | Return from payment and confirm | Passenger | Gateway return | Confirmed booking and ticket, or honest pending | FR-307, FR-403, FR-501…FR-504 |
| J7 | Recover from failed or abandoned payment | Passenger | Failure or return | Retry within hold, or expiry | FR-405 |
| J8 | Hold expires | Passenger | Countdown reaches zero | Expired booking, no charge | FR-304, US-10 |
| J9 | Find and open my bookings and ticket | Passenger | My bookings | Ticket view/download | FR-308, FR-503, FR-505 |
| J10 | Cancel and track refund | Passenger | Booking detail | Refund settled or refusal reason | FR-311, FR-312, FR-407, FR-408 |
| J11 | Register, verify and sign in | Passenger | Register or sign in | Authenticated session | FR-101…FR-105, FR-108, FR-109 |
| J12 | Manage profile, consent and privacy requests | Passenger | Profile | Updated profile or recorded request | FR-106, FR-901…FR-903 |
| J13 | Support a passenger | Operator | Ops lookup | Resolved booking or escalated note | FR-701, FR-702, FR-705 |
| J14 | Retry a failed fulfilment or notification | Operator | Ops detail | Retried or visible failure | FR-703, FR-604 |
| J15 | Manage accounts and roles | Admin | Admin accounts | Role changed and audited | FR-801, FR-802, FR-805 |
| J16 | Change configuration | Admin | Admin config | Saved and audited | FR-803, FR-805 |
| J17 | Investigate the audit log | Admin | Admin audit | Findings identified | FR-804, FR-806 |
| J18 | Resolve a reconciliation difference | Admin | Reconciliation | Difference explained and corrected by entry | FR-410, NFR-403 |
| J19 | Wait for admission at peak | Passenger | Search or checkout during peak | Admitted, or retry with fallback | NFR-504 |

---

## 5. Passenger flows

### J1 — Search for a journey

```mermaid
flowchart TD
    A["Home: origin, destination, date"] --> B{"Fields valid?"}
    B -->|No| C["Inline validation; focus first error"]
    C --> A
    B -->|Yes| D["Search results"]
    D --> E{"Journeys?"}
    E -->|Yes| F["Results list"]
    E -->|No journeys that day| G["Empty: no journeys operate on this date"]
    E -->|Provider unavailable| H["Error: service temporarily unavailable"]
    E -->|Outside pilot route| I["Empty: route not served"]
    G --> J["Change date"]
    H --> K["Retry"]
    I --> A
```

Steps:

1. The form asks for origin, destination and travel date (FR-201). On the pilot
   route the station pair may be preselected, but the fields remain visible so
   the passenger knows what is being searched.
2. Validation is inline and on submit; the first invalid field receives focus.
3. Results show train identity, departure, arrival, duration, class, fare in BDT
   and availability (FR-202). Availability carries a "checked at" time and is
   never shown past its snapshot TTL (FR-205).
4. Four distinct outcomes, never collapsed into one: results, no journeys that
   day, route not served, provider unavailable (FR-204, FR-207).
5. Search is not blocked by sign-in; booking requires it (BR-007).

### J2 — Inspect a journey

1. The passenger opens a result.
2. Detail shows the full timetable for the service, classes, fares, charges and
   the same availability timestamp as the result.
3. Primary action: **Select seats** (or **Select class** in class-only mode).
4. Back returns to the same result set without losing the search.

### J3 — Select class and seats, acquire hold

```mermaid
flowchart TD
    A["Journey detail"] --> B["Choose class and passenger count"]
    B --> C{"Provider exposes seat-level?"}
    C -->|Yes| D["Seat map and accessible seat list"]
    C -->|No| E["Class availability only"]
    D --> F["Confirm selection"]
    E --> F
    F --> G["Place hold with provider"]
    G -->|Granted| H["Booking created; countdown starts"]
    G -->|Seats gone| I["Conflict: seats changed; choose again"]
    G -->|Provider error| J["Error: could not hold; retry"]
    I --> B
    J --> B
```

Rules:

- The design supports both Q-20 outcomes. The mode is set by the provider
  adapter, not by a user preference, and the interface never offers a seat map
  the provider cannot honour.
- Where seats are selectable, an equivalent **list view** exists; the seat map is
  never the only way to choose (NFR-702, WCAG 2.2).
- The hold is placed by the server (FR-303); the UI does not show "seats held"
  until the hold reference exists.
- A conflict is a normal outcome, not an error page: explain that availability
  changed, keep the passenger's class and count, and offer alternatives (US-08).
- Passenger count is bounded by remaining availability where known.

### J4 — Enter passenger details

1. One panel per passenger, generated from the provider-defined field schema
   (FR-302, Q-10). The UI shows only fields the provider requires.
2. Required fields are marked; optional fields are labelled. No field is
   inferred from the account unless the provider accepts the account holder as
   a passenger and the passenger confirms it.
3. Autocomplete tokens and correct input modes are set per field type.
4. Errors appear inline and in a summary at the top; the summary links to each
   field. Entered data survives a validation round-trip.
5. If the same traveller already has an active booking on the same journey, the
   screen surfaces that booking and stops before a second one is created
   (FR-310, Should). It does not guess which booking should be cancelled.
6. The countdown from J3 remains visible.

### J5 — Review and pay

```mermaid
flowchart TD
    A["Review: journey, passengers, fare, charges, total"] --> B{"Hold still valid?"}
    B -->|No| C["Expired: payment not offered; start again"]
    B -->|Yes| D["Choose an enabled instrument"]
    D --> E["Create payment intent"]
    E --> F["Redirect to hosted payment surface"]
    F --> G["Gateway return"]
    G --> H["Verify: do not trust return alone"]
```

Rules:

- The summary is the contract: journey, passengers, fare, itemised charges,
  total in BDT, and the hold expiry (FR-305, FR-203, US-10).
- Payment is offered only while the hold is valid; at expiry the primary action
  becomes **Start again**, not a disabled payment button with no explanation.
- Instruments come from the payment provider's enabled list (FR-401). The UI
  does not advertise an instrument that is not currently enabled.
- Submission is single-action: the button becomes busy, the same idempotency key
  is reused on retry, and a duplicate tap cannot create a second booking
  (FR-306).

### J6 — Return from payment and confirm

```mermaid
flowchart TD
    A["Return URL"] --> B["Confirming payment"]
    B --> C{"Booking state"}
    C -->|CONFIRMED| D["Confirmation and ticket"]
    C -->|PAID, fulfilment pending| E["Payment received; issuing ticket"]
    C -->|PAID, fulfilment failed| H["Payment received; ticket failed; automatic refund"]
    C -->|AWAITING_PAYMENT| F["Still confirming; keep waiting"]
    C -->|FAILED or EXPIRED| G["Not completed; retry or restart"]
    E --> D
    H --> I["Refund status visible; no manual intervention"]
    F --> F
```

Rules:

- The return URL is a hint. The screen says **Confirming payment** and polls the
  booking until a verified state is known (FR-403, ADR-A07). It never renders
  "Payment successful" from query parameters.
- `CONFIRMED` shows the booking reference and the ticket, and states that the
  ticket was also sent by email/SMS (FR-307, FR-502).
- `PAID` but not yet fulfilled shows a distinct "payment received, issuing
  ticket" state — not success, not failure.
- If payment succeeded but fulfilment fails, the screen says **Payment received
  — ticket could not be issued; an automatic refund is in progress**. It does not
  offer a retry that could charge twice, and it does not ask the passenger to
  contact support (FR-406). The refund is tracked on the booking.
- A successful payment exposes a **receipt** on the confirmation and booking
  detail (FR-409, Should). The receipt is a separate document from the ticket.
- If verification takes longer than the polling window, the screen gives the
  booking reference and says confirmation will follow; it does not claim
  failure. This is the honest state for a delayed IPN.

### J7 — Failed or abandoned payment

| Situation | UI state | Next action |
| --- | --- | --- |
| Gateway declined | **Payment not completed** with provider reason where available | Retry while hold valid |
| Passenger abandoned | Booking remains awaiting payment until expiry | Resume from My bookings or email link |
| Return without verified outcome | **Still confirming** | Poll; then booking reference |
| Retry | Same booking and hold, new payment attempt | No second booking |

A failed attempt never discards the booking while the hold is alive. Retry
reuses the held seats.

### J8 — Hold expires

1. Countdown is always visible during checkout, not only on the review step.
2. Warnings at the configured thresholds (for example 2 minutes and 30 seconds)
   are announced politely to assistive technology, not every second.
3. At expiry the server releases the seats (FR-304). The page switches to
   **Hold expired**, removes payment, and offers **Start again**.
4. Entered passenger details are retained in the page where possible so the
   passenger does not retype them; the new booking still revalidates the fields
   against the provider.

### J9 — My bookings and ticket

1. Signed-in passengers see only their own bookings, newest first (FR-308).
2. Each row shows reference, journey, travel date, passenger count, status and
   amount.
3. Opening a booking shows the event history with timestamps (FR-309).
4. A confirmed booking offers **View ticket** and **Download**; a re-send action
   is available where FR-505 applies.
5. If a ticket is re-issued after a provider change, only the current ticket is
   downloadable and the previous document is marked invalid (FR-506, Should).
   The old document is never presented as usable.
6. A successful payment exposes a **receipt**, separate from the ticket
   (FR-409, Should).
7. An unknown or another passenger's reference returns a neutral "No booking
   found for this account" — never confirming that the reference exists.

### J10 — Cancel and track refund

```mermaid
flowchart TD
    A["Booking detail: Cancel"] --> B["Fetch eligibility and quote"]
    B -->|Eligible| C["Show fee and refundable amount"]
    B -->|Not eligible| D["Refused with provider reason"]
    B -->|Provider unavailable| E["Cannot quote now; retry later"]
    C --> F{"Passenger confirms?"}
    F -->|No| A
    F -->|Yes| G["Cancellation accepted; refund pending"]
    G --> H["Refund submitted"]
    H --> I["Refund settled"]
```

Rules:

- Eligibility and charges are shown **before** confirmation (FR-312, BR-003).
  The quoted fee is the amount later reconciled; the screen does not recompute it
  locally.
- The confirmation names the booking, the fee and the refundable amount, and
  states that the refund goes to the original instrument (BR-004).
- A refusal is a valid outcome with the provider's stated reason (US-11), not a
  generic failure.
- After acceptance, the booking shows **Cancellation accepted** and the refund
  progresses through **Refund pending** → **Refund submitted** → **Refunded**
  (FR-408).
- A repeated cancellation request returns the existing decision and never shows
  a second refund (FR-407).

### J11 — Register, verify and sign in

| Step | Screen | Behaviour | Requirements |
| --- | --- | --- | --- |
| 1 | Register | Mobile or email identifier; consent notice; no password disclosure | FR-101, FR-901 |
| 2 | Verify | One-time code; paste allowed; resend throttled; expiry shown. Code length follows the SMS provider (Q-22) | FR-102, FR-109 |
| 3 | Sign in | Identifier and password; staff additionally TOTP | FR-103, FR-108 |
| 4 | Forgot password | Neutral response whether or not the identifier exists | FR-104 |
| 5 | Reset | Single-use token; success revokes other sessions | FR-104 |
| 6 | Lockout | Explain throttling without disclosing account existence | FR-109 |

Sign-in returns the passenger to the page that required authentication. Staff
sign-in lands on the staff home, never on a passenger page.

### J12 — Profile, consent and privacy

1. Profile shows and edits only contact details the account owns (FR-106).
2. Consent is listed by purpose with policy version and date; withdrawal is a
   recorded action, not an unticked box that silently changes history (FR-901).
3. **Export my data** creates a request and shows its status (FR-902).
4. **Delete my account** explains what will be deleted and what must be retained
   under a legal obligation, then records the request (FR-903, NFR-607). It does
   not promise immediate erasure of financial records.

---

## 6. Staff flows

### J13 — Operator supports a passenger

```mermaid
flowchart TD
    A["/ops/bookings"] --> B["Search by reference, mobile or email"]
    B --> C["Matching bookings"]
    C --> D["Booking detail"]
    D --> E["Passengers, payment, ticket, event history"]
    D --> F["Add internal support note"]
    D --> G{"Failure present?"}
    G -->|Fulfilment failed| H["Retry fulfilment"]
    G -->|Notification failed| I["Retry notification"]
    H --> J["Result recorded; audit entry"]
    I --> J
```

Rules:

- Lookup returns within the 2 s target (US-19).
- The detail is read-only for fares, availability and confirmed bookings
  (FR-707). No edit control is rendered for them.
- Support notes carry the operator identity and timestamp and are never visible
  to the passenger (FR-705).
- A retry is idempotent; the UI shows the resulting state, not just "sent".

### J14 — Operator retries a failed action

1. Failed fulfilment or notification is visible with the failure reason and
   attempt count (FR-604).
2. **Retry** asks for confirmation, then shows in-progress and the outcome.
3. Repeated retry does not duplicate the underlying side effect (FR-703).

### J15 — Admin manages accounts and roles

```mermaid
flowchart TD
    A["/admin/accounts"] --> B["Find account"]
    B --> C["Account detail"]
    C --> D["Change role or status"]
    D --> E["Confirm with before and after"]
    E --> F["Save"]
    F --> G["Audit entry written"]
    F --> H["Privileged sessions revoked where required"]
```

Rules:

- Role change shows the current and proposed role, and the access that changes.
- Disabling an account is reversible; the confirmation explains the effect.
- Every change writes an audit entry with actor, target, before and after
  (FR-805). The UI states that the entry cannot be deleted (FR-806).
- Revoking a role terminates that user's privileged sessions (US-21).

### J16 — Admin changes configuration

1. Only non-secret values and flags are editable (FR-803).
2. Secrets are shown as "managed externally" with no value and no edit control.
3. Saving shows old and new values in the confirmation and writes an audit
   entry (FR-805).

### J17 — Admin investigates the audit log

1. Filter by actor, action and time range (FR-804).
2. Results are newest first, with actor, action, target, timestamp and
   correlation ID.
3. Opening an entry shows before and after values in a readable diff.
4. There is no delete or edit control anywhere in the audit interface
   (FR-806).

### J18 — Admin resolves a reconciliation difference

1. The view compares ledger totals with the provider settlement report for a
   date (FR-410).
2. Differences are listed with booking references and amounts.
3. A difference is explained and corrected by a compensating entry, never by
   editing a ledger row (NFR-403).
4. The screen states when the report is incomplete or unavailable rather than
   showing a zero difference.

---

## 7. Cross-cutting interaction rules

### 7.1 Submission and idempotency

| Situation | UI behaviour |
| --- | --- |
| Double tap or double submit | Control becomes busy after the first activation; repeated submission reuses the same idempotency key (FR-306) |
| Timeout after submit | Show **We are checking your request**, then resolve by reading state; never show a failure for an unknown outcome |
| Retry after failure | Same key where the request may have been received; new key only when the action is genuinely new |
| Back button during checkout | Warn that leaving does not release the hold; return restores the booking if it still exists |

### 7.2 Session and access

| Situation | UI behaviour |
| --- | --- |
| Session expired | Inline sign-in dialog, then return to the same page; no silent loss of the booking |
| Wrong role | Access-denied page with a safe route home; attempt audited |
| Another passenger's reference | Neutral not-found; never confirm existence |
| Staff route opened by passenger | Access denied, no data rendered |

### 7.3 Provider and network states

| Situation | UI behaviour |
| --- | --- |
| Provider unavailable | **Service temporarily unavailable**; search degrades, booking fails closed; retry offered (FR-204, NFR-302) |
| Availability older than TTL | Not shown as current; refresh or explain (FR-205) |
| Hold declined | **Seats changed** with alternatives; no booking created (US-08) |
| Payment outcome unknown | **Still confirming** with reference; never a false success (FR-403) |
| Network offline | Keep the page; explain that the action was not sent; retry when online |

### 7.4 Time, money and locale

- All times display in **Asia/Dhaka** (NFR-707); the date and time are shown
  separately, never as an ambiguous numeric string.
- Money displays with the **BDT** prefix and two decimals only when needed;
  totals are never rounded in the UI (NFR-405).
- The interface is English, with all strings externalised (NFR-706). No layout
  assumes a fixed string length.

### 7.5 Loading, empty, success and error

Every screen defines all four. The rules are:

- **Loading** uses skeletons for content and a busy state for the action that
  caused it. No full-page spinner when the header and summary can remain.
- **Empty** explains why there is nothing and what to do next. "No journeys
  operate on this date" and "Service temporarily unavailable" are different
  screens, not the same blank table.
- **Success** states what happened and what happens next. Confirmation is not a
  toast that disappears before it is read.
- **Error** names the problem, preserves the passenger's input, and offers a
  next action. No error code is the only message.

### 7.6 Peak admission queue (J19)

At a release peak the system may admit sessions through a controlled queue rather
than failing them (NFR-504). This is a distinct state, not an error page.

1. The waiting screen says the service is busy, not broken, and that the
   passenger's place is being held.
2. Position or estimated wait is shown only when the admission controller can
   provide a trustworthy value; otherwise the screen says it is checking and
   retries automatically.
3. The passenger's search or booking intent is preserved; the queue does not
   discard a held booking.
4. The page retries on a bounded interval and announces a change of state
   politely. It does not auto-refresh so aggressively that it becomes the load.
5. If the wait ends without admission, the screen offers a retry and a clear
   fallback; it never shows an error page or a dead end.
6. Queue membership is never presented as a guarantee of a seat. Seats remain
   subject to availability when admitted.

---

## 8. Internal state to passenger language

| Internal state | Passenger label | Tone |
| --- | --- | --- |
| `DRAFT` | Preparing booking | Neutral; usually too brief to show |
| `PENDING_HOLD` | Holding seats | Neutral with countdown |
| `AWAITING_PAYMENT` | Awaiting payment | Action required |
| `PAID` | Payment received — confirming | Reassuring; not yet success |
| `CONFIRMED` | Confirmed | Success |
| `COMPLETED` | Journey completed | Neutral |
| `EXPIRED` | Hold expired | Neutral; restart offered |
| `CANCELLED` | Cancelled | Neutral |
| `REFUNDED` | Refunded | Success |
| `FAILED` | Not completed | Neutral; reason and next step |
| Cancellation `QUOTED` | Cancellation quote | Informational |
| Cancellation `REQUESTED` | Cancellation requested | In progress |
| Cancellation `ACCEPTED` | Cancellation accepted | In progress |
| Cancellation `REFUSED` | Not eligible for cancellation | Neutral with reason |
| Refund `PENDING` | Refund pending | In progress |
| Refund `SUBMITTED` | Refund submitted | In progress |
| Refund `SETTLED` | Refunded | Success |
| Refund `FAILED` | Refund needs attention | Warning; support path |

Internal enum names never appear in the passenger interface. Staff screens may
show the enum alongside the label where precision helps support and audit.

---

## 9. Traceability

| Screen or flow | Requirements | Stories |
| --- | --- | --- |
| Home and search | FR-201, FR-207 | US-06 |
| Results and empty/error states | FR-202…FR-205 | US-06, US-07 |
| Journey detail | FR-206 | US-06 |
| Class and seat selection | FR-301, FR-303, FR-304 | US-08 |
| Passenger details | FR-302, FR-310 | US-08 |
| Review and pay | FR-305, FR-401, FR-402 | US-10, US-13 |
| Payment return | FR-403, FR-404, FR-406 | US-13, US-14 |
| Failure and retry | FR-405 | US-15 |
| Confirmation and ticket | FR-307, FR-409, FR-501…FR-504, FR-506 | US-17 |
| My bookings and history | FR-308, FR-309, FR-408 | US-12 |
| Cancellation and refund | FR-311, FR-312, FR-407, FR-408 | US-11, US-16 |
| Registration and sign-in | FR-101…FR-105, FR-107…FR-110 | US-01…US-05 |
| Profile and privacy | FR-106, FR-901…FR-904 | US-22 |
| Operator lookup and detail | FR-701, FR-702, FR-705 | US-19 |
| Operator retry | FR-703, FR-604 | US-20 |
| Admin accounts and roles | FR-801, FR-802, FR-805, FR-906 | US-21 |
| Admin config | FR-803, FR-805 | — |
| Admin audit | FR-314, FR-804…FR-806, FR-906, FR-907 | US-21 |
| Reconciliation | FR-410, NFR-403 | US-16 |
| Peak admission queue | NFR-504 | — |
| Accessibility | NFR-701…NFR-705 | — |

### 9.1 Requirements without a dedicated screen

Some requirements are enforced below the interface or intentionally have no
screen. They still have a defined UI consequence.

| Requirement | UI consequence |
| --- | --- |
| FR-107, FR-110 | Authorisation is server-enforced. A forbidden route renders the access-denied state, never a hidden control as the only defence. |
| FR-313 | Guest checkout is **not offered**; booking starts from an authenticated session (BR-007). |
| FR-314 | Reconciliation and orphan resolution run on a schedule. Resolutions appear in the audit log as system-actor entries; there is no manual resolution screen. |
| FR-411 | No card number, CVV or track data is ever rendered or collected; the hosted payment surface owns card entry. |
| FR-412 | There is no currency selector; all amounts are BDT. |
| FR-601, FR-603 | Delivery status is shown on the booking and in the operator notification view; the outbox itself has no passenger screen. |
| FR-605 | No marketing preferences or opt-ins are shown; only service messages exist. |
| FR-807 | Retired; no control exists. |
| FR-904 | Retention is enforced by scheduled jobs; the privacy screen explains it rather than offering manual deletion of retained records. |
| FR-905 | Health and readiness endpoints have no user interface. |
| FR-907 | Breach investigation uses audit search and correlation IDs; reporting is an operational process with no dedicated MVP screen. |
| FR-908 | Walk-up and assisted booking are **not offered**; operators cannot create a booking on a passenger's behalf. |

### 9.2 Non-functional requirements with a UI consequence

| NFR | UI consequence |
| --- | --- |
| NFR-103 | No cardholder data fields; payment is hosted. |
| NFR-107 | Throttling and lockout states are explained without disclosing account existence. |
| NFR-203, NFR-204 | System fonts, no transactional hero imagery, skeletons and lightweight components (see `DESIGN_SYSTEM.md` §12). |
| NFR-205 | Payment return shows a verifying state and polls; it does not wait on a silent page. |
| NFR-206 | Catalogue staleness is surfaced on the operator catalogue screen and as an availability timestamp. |
| NFR-302 | Provider outage has a distinct, honest error state; booking fails closed. |
| NFR-401 | Seat conflict is a normal recoverable state, not a generic error. |
| NFR-402, NFR-404 | Duplicate or invalid transitions resolve to the true state; the UI shows it rather than guessing. |
| NFR-403 | Reconciliation shows unexplained differences; it never renders a false zero. |
| NFR-405 | Money is displayed from integer minor units; no floating-point artefacts. |
| NFR-504 | Peak admission uses a waiting room, not an error page. |
| NFR-601, NFR-602 | Consent is explicit and versioned; only provider-required fields are requested. |
| NFR-606, NFR-607 | Privacy requests show status and explain statutory retention. |
| NFR-701…NFR-707 | WCAG 2.2 AA, keyboard, screen reader, 360 px, browser support, English strings, Asia/Dhaka. |
| NFR-901 | Support-facing errors can show a correlation ID alongside the booking reference. |

The remaining NFRs (security controls, availability, scale, encryption,
observability and delivery) are enforced by the platform and have no passenger
surface; they are not silently treated as satisfied by this document.

### 9.3 Deliberately absent from the interface

| Excluded capability | Requirement | Design rule |
| --- | --- | --- |
| Guest checkout | FR-313 (Won't) | No "continue as guest" control anywhere |
| Multi-currency | FR-412 (Won't) | No currency selector; BDT labels only |
| Marketing consent | FR-605 (Won't) | No newsletter or promotional opt-in |
| Walk-up / assisted booking | FR-908 (Won't) | Operator screens cannot create a booking |
| Card data entry | FR-411 (Must not) | No card fields, even on validation responses |
| Operator fare/availability edits | FR-707 (Must not) | No such controls; direct URL denied |
| Operator role/config changes | FR-706 (Must not) | Admin-only routes; direct URL denied |
| Audit deletion | FR-806 (Must not) | No delete/edit control in the audit UI |

---

## 10. Decisions and open questions

The UI's response to unresolved inputs is recorded in
[`../decisions/ADR-0005-mvp-ui-defaults.md`](../decisions/ADR-0005-mvp-ui-defaults.md).

| ID | Status | Effect on the journeys |
| --- | --- | --- |
| Q-UI-01 | Deferred | Neutral brand placeholder; final visual identity when supplied |
| Q-UI-02 | Resolved for UI | Instruments render from the provider's enabled list; the launch set remains a provider fact |
| Q-UI-03 | Resolved for UI | Ticket service generates the scannable code; UI adds a text reference |
| Q-UI-04 | Resolved for MVP | English only; Bangla is post-MVP |
| Q-20 | MVP default | Class-only selection ships first; seat-map mode is capability-gated |
| Q-10 | Open — provider | Passenger fields remain runtime-schema-driven |
| Q-14 | Open — organisational | Operator actions remain limited to FR-701…FR-707 |
| Q-18 | Open | Stack affects implementation, not the journeys |
| Q-19 | Open — commercial | A service fee is itemised only if one exists |
| Q-22 | Open — vendor | OTP length and delivery states remain vendor-neutral |
| B-01 | Open — critical | No real provider content; go-live remains blocked |

Q-08 (refund responsibility) is resolved; its operating model is accepted and
reflected in the cancellation flow.

---

## 11. Related documents

- [`WIREFRAMES.md`](WIREFRAMES.md) — page layouts and states
- [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) — tokens, components, accessibility
- [`../decisions/ADR-0005-mvp-ui-defaults.md`](../decisions/ADR-0005-mvp-ui-defaults.md) — UI defaults for unresolved inputs
- [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md)
- [`../02-requirements/USER_STORIES.md`](../02-requirements/USER_STORIES.md)
- [`../06-database/TRANSACTION_DESIGN.md`](../06-database/TRANSACTION_DESIGN.md)
