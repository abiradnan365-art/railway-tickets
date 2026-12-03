# Wireframes — Railway Ticket Booking System

**Status:** Approved — 2026-12-03
**Stage:** 6 (UI/UX Design)
**Date:** 2026-12-03
**Scope:** Layout and hierarchy only. No frontend components are implemented.

---

## 1. How to read this document

These are **low-fidelity wireframes**: boxes, labels and order of information.
They deliberately contain no colour, imagery, brand or final typography — those
are in [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md), and the brand itself is unresolved
(Q-UI-01).

- `[ ]` is a control, `( )` a radio, `[x]` a checked control.
- `...` means the pattern repeats.
- Numbered annotations `(1)`, `(2)` are explained under each wireframe.
- Mobile frames are 360 px wide; desktop frames assume a 1200 px container.
- Placeholders such as `[Origin]`, `[Class A]`, `[Train]` are **not** invented
  values; the pilot route, classes and trains come from configuration and
  provider data.
- Every screen is specified in four states: loading, empty, error, success. A
  screen that cannot describe its own empty state is incomplete.

---

## 2. Layout system (summary)

Full tokens and rules are in [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) §5–§7.

| Breakpoint | Width | Grid | Gutter | Typical layout |
| --- | --- | --- | --- | --- |
| `xs` | 320–479 px | 4 columns | 16 px | Single column; bottom navigation |
| `sm` | 480–767 px | 4 columns | 16 px | Single column, wider cards |
| `md` | 768–1023 px | 8 columns | 24 px | Two-column forms; results as rows |
| `lg` | 1024–1279 px | 12 columns | 24 px | Sticky summary; side navigation for staff |
| `xl` | ≥ 1280 px | 12 columns | 32 px | Max 1200 px container; 720 px reading measure |

Rules:

- The passenger journey must work from **320 px** upward (NFR-704 requires
  360 px; 320 px is the WCAG 2.2 reflow floor).
- Content never requires horizontal scrolling; the seat map is the one
  deliberate exception and always has a list alternative.
- Touch targets are at least 44 × 44 px, exceeding the 24 × 24 px WCAG minimum.
- The primary action is in the same visual position on every step of a flow.

---

## 3. Page hierarchy

```
Public
├── /                         Home and search
├── /search                   Results
├── /journeys/:serviceId      Journey detail (Should)
└── /sign-in, /register, /verify, /forgot-password, /reset-password

Passenger (authenticated)
├── /book/:serviceId/select   Step 1 — class and seats
├── /book/:bookingId/passengers  Step 2 — passenger details
├── /book/:bookingId/review   Step 3 — review and pay
├── /payment/return           Step 4 — verify payment
├── /bookings/:reference/confirmation  Result — confirmed
├── /bookings                 My bookings
├── /bookings/:reference      Booking detail
│   ├── /cancel               Cancellation quote
│   └── /ticket               Ticket
└── /profile                  Profile, consent, privacy

Operator
├── /ops/bookings             Lookup
├── /ops/bookings/:reference  Detail and support actions
├── /ops/notifications        Failed notifications (Should)
└── /ops/catalogue            Catalogue sync status (Should)

Admin
├── /admin/accounts           Accounts
├── /admin/roles              Roles
├── /admin/config             Configuration (Should)
├── /admin/audit              Audit log
└── /admin/reconciliation     Reconciliation (Should)
```

---

## 4. Global shells

### 4.1 Passenger, mobile

```
+----------------------------------------+
| [<]  [Product]              [Account]  |  (1)
+----------------------------------------+
|                                        |
|  Page title                            |  (2)
|  Context line                          |
|                                        |
|  content                               |
|                                        |
|                                        |
+----------------------------------------+
| [Search]    [Bookings]    [Profile]    |  (3)
+----------------------------------------+
```

1. Back is present only when there is a meaningful previous step; otherwise the
   logo returns to search.
2. One `h1` per page. The context line carries date, route or step, never both.
3. Bottom navigation appears for passenger routes only. It is **hidden during
   checkout** and on staff routes.

### 4.2 Passenger, desktop

```
+--------------------------------------------------------------------------------+
| [Logo] [Product]       Search   My bookings            [Account v]             |
+--------------------------------------------------------------------------------+
|                                                                                |
|   +----------------------------------------------------------------------+     |
|   |  main content, max 1200 px, centred                                  |     |
|   +----------------------------------------------------------------------+     |
|                                                                                |
+--------------------------------------------------------------------------------+
|  Legal · Privacy · Contact                                                     |
+--------------------------------------------------------------------------------+
```

### 4.3 Checkout shell

```
+----------------------------------------+
| [Logo]   Step 2 of 4      [Cancel]     |  (1)
+----------------------------------------+
|  (1) Seats -- (2) Passengers -- (3) Pay|  (2)
+----------------------------------------+
|                                        |
|  content                               |
|                                        |
+----------------------------------------+
|  Hold expires in 09:42                 |  (3)
+----------------------------------------+
```

1. **Cancel and return** is explicit; navigating away mid-checkout must never be
   a stray tap.
2. The stepper shows position, not a promise that every step is skippable.
3. The hold countdown is persistent from the moment the hold exists (US-10).

### 4.4 Staff shell

```
+----------------+---------------------------------------------------------------+
| [Logo] Admin   |  Accounts                                   [Role] [Sign out] |
|                |---------------------------------------------------------------|
| > Accounts     |  [Search accounts]                  [ + New account ]         |
|   Roles        |                                                               |
|   Config       |  Name        Role      Status    Last sign-in      Action     |
|   Audit        |  ----------  --------  --------  ---------------  --------    |
|   Recon.       |  [Name]      Admin     Active    02 Dec 2026      [Open]      |
|                |  [Name]      Operator  Disabled  28 Nov 2026      [Open]      |
+----------------+---------------------------------------------------------------+
```

- Sidebar collapses to a drawer below 1024 px.
- The role badge is always visible; a staff member should never be unsure which
  role they are acting in.
- Destructive actions are never in the row itself; they live in the detail view
  behind a confirmation.

---

## 5. Search and results

### 5.1 Home and search — mobile

```
+----------------------------------------+
| [Product]                    [Sign in] |
+----------------------------------------+
|  Where do you want to go?              |  (1)
|                                        |
|  From                                  |
|  [ Select origin              v ]      |  (2)
|                                        |
|  To                                    |
|  [ Select destination         v ]      |
|                                        |
|  Travel date                           |
|  [ 03 Dec 2026            [cal] ]      |  (3)
|                                        |
|  (i) Pilot route: [Origin] to [Dest]   |  (4)
|                                        |
|  [        Search journeys        ]     |  (5)
|                                        |
|  ------------------------------------  |
|  Live availability                     |  (6)
|  Secure payment                        |
|  Ticket by email and SMS               |
+----------------------------------------+
```

1. The `h1` states the task, not the brand.
2. Station selection uses a searchable select, not a free-text field that can
   produce an unserved station.
3. Date input opens a calendar; typing is also allowed. Past dates are disabled.
4. The pilot-route notice sets expectations before a search fails (FR-207).
5. One primary action. Disabled until origin, destination and date are present.
6. Reassurance is factual and matches requirements; no invented promises.

**States**

| State | Presentation |
| --- | --- |
| Loading | Button busy; form remains editable |
| Empty | Not applicable before search |
| Error | Inline field errors plus summary; provider outage shown after search, not here |
| Success | Navigates to results |

**Desktop** — search card occupies the left 5 columns, the reassurance panel the
right 4; the form does not stretch to full width.

### 5.2 Results — mobile

```
+----------------------------------------+
| [<]  [Product]                         |
+----------------------------------------+
| 03 Dec 2026 · [Origin] to [Dest]       |  (1)
| [ Edit search ]                        |
| Availability checked 2:14 PM           |  (2)
+----------------------------------------+
| [ All classes v ]      [ Sort: Fare v ]|  (3)
+----------------------------------------+
| +------------------------------------+ |
| | 07:00  ->  12:30        5h 30m     | |  (4)
| | [Train] · [Train no.]              | |
| |                                    | |
| | [Class A]        BDT 1,250         | |
| | 42 seats         [ Select ]        | |
| +------------------------------------+ |
| | 09:15  ->  14:45        5h 30m     | |
| | ...                                | |
| +------------------------------------+ |
+----------------------------------------+
```

1. The search context is visible and editable; results are never a dead end.
2. Availability freshness is explicit (FR-205). If it is stale, the list
   refreshes rather than displaying old numbers as current.
3. Filtering and sorting are **Could**, not MVP. They appear here only because
   the layout must not break when they are added; MVP ships without them.
4. Each card carries train identity, times, duration, class, fare in BDT and
   availability (FR-202).

**States**

| State | Presentation |
| --- | --- |
| Loading | Three skeleton cards; header and edit-search remain |
| Empty — no journeys | "No journeys operate on [date]." Change-date action |
| Empty — route not served | "This route is not served yet." Link to pilot route |
| Error — provider down | "Service temporarily unavailable." Retry; no stale results (FR-204) |
| Error — validation | Return to search with fields marked |
| Success | Cards with availability and a single action |

### 5.3 Results — desktop

```
+--------------------------------------------------------------------------------+
| [Logo] [Product]       Search   My bookings            [Account v]             |
+--------------------------------------------------------------------------------+
| 03 Dec 2026 · [Origin] to [Dest]   [Edit search]      Checked 2:14 PM          |
+--------------------------------------------------------------------------------+
| Train            Depart  Arrive  Duration  Class     Fare      Seats   Action  |
| --------------   ------  ------  --------  --------  --------  ------  ------  |
| [Train] [No.]    07:00   12:30   5h 30m    [Class A] BDT 1,250  42    [Select] |
| [Train] [No.]    09:15   14:45   5h 30m    [Class B] BDT 850    18    [Select] |
+--------------------------------------------------------------------------------+
```

On desktop the result is a row, not a card: comparison is the task. Below
768 px the same data becomes cards.

### 5.4 Journey detail — mobile (Should)

```
+----------------------------------------+
| [<]  Journey details                   |
+----------------------------------------+
| [Train] · [Train no.]                  |
| 03 Dec 2026                            |
+----------------------------------------+
| [Origin]        dep 07:00              |
|   |                                    |
|   |  5h 30m                            |
|   v                                    |
| [Destination]   arr 12:30              |
+----------------------------------------+
| [Class A]   BDT 1,250   42 seats       |
| [Class B]   BDT 850     18 seats       |
+----------------------------------------+
| Fare includes provider fare.           |  (1)
| Any separate charge is itemised.       |
+----------------------------------------+
| [        Select seats           ]      |
+----------------------------------------+
```

1. The fare statement mirrors BR-005 without inventing a service fee.

### 5.5 Peak admission queue

```text
+----------------------------------------+
| [Product]                              |
+----------------------------------------+
|              [ .... ]                  |
|                                        |
|  The service is busy                   |
|  We are holding your place.            |
|                                        |
|  Checking for a free place...          |
|  [##########----------]                |
|                                        |
|  Your search is saved.                 |
|  Please do not refresh.                |
|                                        |
|  [ Try again now ]                     |
+----------------------------------------+
```

1. The wording says the service is **busy**, not broken (NFR-504).
2. A percentage or estimated wait is shown only when the admission controller can
   provide a trustworthy value; otherwise the screen says it is checking.
3. The search or booking intent is preserved; the queue does not discard a held
   booking.
4. Retry is automatic and also available manually; the queue is not an error
   page.
5. Being in the queue is never presented as a guarantee of a seat.

**States**: waiting, admitted (redirect to the requested page), wait ended without
admission (retry plus fallback), provider unavailable (the distinct error state,
not the queue).

---

## 6. Booking flow

### 6.1 Class and seat selection — seat-level mode

```
+----------------------------------------+
| Step 1 of 4                 [Cancel]   |
+----------------------------------------+
| Coach [A v]      42 seats              |
| Legend: [ ] free  [x] selected         |  (1)
|         [-] taken                      |
+----------------------------------------+
|  +----------------------------------+  |
|  | 01 [ ]  02 [ ]  03 [x]  04 [-]   |  |
|  | 05 [ ]  06 [ ]  07 [ ]  08 [ ]   |  |  (2)
|  | 09 [ ]  10 [ ]  11 [-]  12 [ ]   |  |
|  | 13 [ ]  14 [ ]  15 [ ]  16 [ ]   |  |
|  +----------------------------------+  |
|                                        |
| [ Switch to seat list ]                |  (3)
+----------------------------------------+
| Selected: 03                   [Clear] |
| 1 passenger                            |
| [        Continue              ]       |  (4)
+----------------------------------------+
| Hold not yet placed                    |  (5)
+----------------------------------------+
```

1. State is never conveyed by colour alone; free, selected and taken also carry
   a shape or symbol and text (WCAG 1.4.1).
2. The seat map scrolls horizontally inside its container if needed; the page
   itself never scrolls sideways.
3. The list view is mandatory, not a fallback hidden at the bottom. Keyboard and
   screen-reader users get the same capability.
4. Continue is enabled only when the selected count equals the passenger count.
5. No hold exists until the server confirms it; the footer says so.

### 6.2 Class selection — class-only mode (Q-20 fallback)

```
+----------------------------------------+
| Step 1 of 4                 [Cancel]   |
+----------------------------------------+
| Class            Fare        Available |
| ( ) [Class A]    BDT 1,250   42 seats  |  (1)
| ( ) [Class B]    BDT 850     18 seats  |
+----------------------------------------+
| Passengers                             |
| [ - ]  2  [ + ]                        |  (2)
+----------------------------------------+
| (i) Seats are allocated by the railway.|  (3)
|                                        |
| [        Continue              ]       |
+----------------------------------------+
```

1. Availability is a count, not a seat map the provider cannot support.
2. The stepper is bounded by available count.
3. This sentence is shown **only** in class-only mode; it prevents the passenger
   expecting a seat they chose.

### 6.3 Passenger details

```
+----------------------------------------+
| Step 2 of 4                 [Cancel]   |
+----------------------------------------+
| [!] 2 fields need attention            |  (1)
|     - Passenger 1: Mobile              |
|     - Passenger 2: Full name           |
+----------------------------------------+
| Passenger 1                            |
| Full name *                            |
| [________________________________]     |
| Mobile *                               |
| [________________________________]     |  (2)
| [provider-defined field] *             |
| [________________________________]     |
|                                        |
| Passenger 2                            |
| ...                                    |
+----------------------------------------+
| (i) * Required. Fields come from the   |  (3)
|     railway's requirements.            |
+----------------------------------------+
| Hold expires in 09:42                  |  (4)
| [        Continue to review      ]     |
+----------------------------------------+
```

1. The error summary links to each field; it appears after a submit attempt, not
   while the passenger is still typing.
2. Field types, labels and requirements come from the provider field schema
   (FR-302, Q-10). No identity document type is assumed.
3. This explains why a field is being asked for, supporting data minimisation
   (NFR-602).
4. The countdown is visible on every checkout step.

**Duplicate active booking** — shown before the hold is treated as final
(FR-310, BR-006):

```text
+----------------------------------------+
| [!] You already have an active booking |
|     for this journey.                  |
|     Reference [REF]                    |
|     [ View existing booking ]          |
+----------------------------------------+
```

The screen does not auto-cancel the existing booking or create a second one.

### 6.4 Review and pay

```
+----------------------------------------+
| Step 3 of 4                 [Cancel]   |
+----------------------------------------+
| Journey                                |
| 03 Dec 2026 · 07:00 -> 12:30           |
| [Origin] -> [Destination]              |
| [Train] · [Class A]                    |
+----------------------------------------+
| Passengers (2)                         |
| 1. [Name]        Seat 03               |
| 2. [Name]        Seat 04               |
+----------------------------------------+
| Fare                2 x BDT 1,250      |  (1)
| Charges             [itemised or none] |
| ------------------------------------   |
| Total               BDT 2,500          |
+----------------------------------------+
| [ ] I accept the terms and refund      |  (2)
|     policy                             |
+----------------------------------------+
| [        Pay BDT 2,500          ]      |  (3)
| Hold expires in 04:12                  |
+----------------------------------------+
```

1. The total is the sum of displayed lines; the UI never adds an unexplained
   amount (FR-203, BR-005).
2. Terms acceptance is explicit and not pre-checked.
3. Payment is one action; after activation it becomes busy and cannot be
   double-submitted (FR-306).

### 6.5 Payment return

```
+----------------------------------------+
|                                        |
|          [ spinner ]                   |
|                                        |
|        Confirming payment              |  (1)
|                                        |
|  Booking [REF]                         |
|  This usually takes a few seconds.     |
|  Please do not close this page.        |
|                                        |
+----------------------------------------+
```

1. The wording never says "successful" until the server has verified the
   payment (FR-403). The page polls and then moves to one of the outcomes below.

| Verified outcome | Screen |
| --- | --- |
| `CONFIRMED` | Confirmation and ticket |
| `PAID`, fulfilment pending | "Payment received — issuing your ticket" with reference |
| `AWAITING_PAYMENT` after window | "Still confirming" with reference; no failure claim |
| `FAILED` / `EXPIRED` | "Payment not completed" with retry or restart |

### 6.6 Confirmation

```
+----------------------------------------+
| [check]  Booking confirmed             |  (1)
| Reference  [ABC12345]         [Copy]   |
+----------------------------------------+
| 03 Dec 2026 · 07:00 -> 12:30           |
| [Origin] -> [Destination]              |
| 2 passengers · [Class A]               |
| Seats 03, 04                           |
+----------------------------------------+
| Ticket sent to [email] and [mobile]    |  (2)
|                                        |
| [ View ticket ]   [ Download PDF ]     |
+----------------------------------------+
| [ My bookings ]                        |
+----------------------------------------+
```

1. Confirmation is a page, not a toast. It must survive a refresh and be
   reachable later.
2. Delivery wording is honest: "sent" only when the outbox reports a successful
   send; otherwise "being sent" with a re-send option (FR-502, FR-604).

### 6.7 Hold expired

```
+----------------------------------------+
| [!]  Your seat hold has expired        |
+----------------------------------------+
| The seats were released because the    |
| payment was not completed in time.     |
| You have not been charged.             |  (1)
+----------------------------------------+
| [ Start again ]                        |  (2)
| [ Back to search ]                     |
+----------------------------------------+
```

1. The no-charge statement is only shown when the ledger confirms no charge.
2. Starting again revalidates availability; the same seats are not promised.

### 6.8 Payment succeeded, fulfilment failed

```text
+----------------------------------------+
| [!] Payment received                   |
|     We could not issue your ticket.    |
+----------------------------------------+
| An automatic refund is in progress.    |
| You do not need to contact support.    |  (1)
|                                        |
| Booking [REF]                          |
| Refund status: Refund pending          |  (2)
| Amount: BDT [amount]                   |
+----------------------------------------+
| [ View booking ]                       |
+----------------------------------------+
```

1. Payment success and ticket failure are stated separately; neither is hidden
   behind the other.
2. No retry-payment button is offered, because that could charge twice. The
   automatic refund is the recovery path (FR-406).
3. The booking view tracks the refund through **Refund pending** →
   **Refund submitted** → **Refunded**. If the refund itself fails, the status
   becomes **Refund needs attention** with a support path; it is never silently
   left pending.

---

## 7. Post-booking

### 7.1 My bookings

```
+----------------------------------------+
| My bookings                            |
+----------------------------------------+
| [ Upcoming ]   [ Past ]                |  (1)
+----------------------------------------+
| [ABC12345]      03 Dec 2026            |
| [Origin] -> [Destination]   Confirmed  |  (2)
| 2 passengers           BDT 2,500       |
| [ View ]                               |
+----------------------------------------+
| [DEF67890]      28 Nov 2026            |
| [Origin] -> [Destination]   Refunded   |
| 1 passenger            BDT 1,250       |
| [ View ]                               |
+----------------------------------------+
```

**States**

| State | Presentation |
| --- | --- |
| Loading | Two skeleton rows |
| Empty | "No bookings yet." Search action |
| Error | "We could not load your bookings." Retry |
| Success | Newest first, with status and amount |

1. Upcoming and past are separated by travel date; "past" includes cancelled and
   refunded bookings.
2. Status uses the passenger labels in [`USER_FLOWS.md`](USER_FLOWS.md) §8, never
   internal enum names.

### 7.2 Booking detail

```
+----------------------------------------+
| [<]  Booking [ABC12345]                |
+----------------------------------------+
| 03 Dec 2026 · 07:00 -> 12:30           |
| [Origin] -> [Destination]              |
| Status: Confirmed                      |
+----------------------------------------+
| [ Overview ] [ Passengers ] [ Payment ]|  (1)
| [ History ]                            |
+----------------------------------------+
| Overview                               |
| [Train] · [Class A] · Seats 03, 04     |
| Total BDT 2,500                        |
|                                        |
| [ View ticket ]                        |
| [ Cancel booking ]                     |  (2)
+----------------------------------------+
```

1. Tabs are acceptable here because the sections are read, not compared.
2. Cancel is a secondary action, never the primary. It opens the quote screen.

### 7.3 Cancellation quote

```
+----------------------------------------+
| Cancel booking [ABC12345]?             |
+----------------------------------------+
| Cancellation fee        BDT 250        |  (1)
| Refund to original      BDT 2,250      |
| instrument                             |
+----------------------------------------+
| This cannot be undone.                 |  (2)
| Refunds usually take [provider SLA].   |  (3)
+----------------------------------------+
| [ Keep booking ]   [ Confirm cancel ]  |
+----------------------------------------+
```

1. The fee and refundable amount are the provider's quote, displayed before
   confirmation (FR-312). If the quote cannot be obtained, the confirm action is
   disabled and explains why.
2. Irreversible actions state the consequence.
3. The SLA is configuration; the wireframe does not invent a number.

### 7.4 Ticket

```
+----------------------------------------+
| [<]  Ticket                            |
+----------------------------------------+
| +------------------------------------+ |
| | [QR CODE]       [ABC12345]         | |  (1)
| |                                    | |
| | [Origin] -> [Destination]          | |
| | 03 Dec 2026 · 07:00                | |
| | [Class A] · Seat 03                | |
| | Passenger: [Name]                  | |
| +------------------------------------+ |
+----------------------------------------+
| [ Download PDF ]   [ Email again ]     |  (2)
+----------------------------------------+
| Valid only with the scannable code.    |  (3)
+----------------------------------------+
```

1. The QR is a rendered image with a text fallback of the booking reference.
2. Re-send is available where FR-505 applies and never changes booking state.
3. Wording avoids claiming a specific scanner behaviour until Q-UI-03 is
   answered.

### 7.5 Receipt (Should)

```text
+----------------------------------------+
| [<]  Receipt                           |
+----------------------------------------+
| [Product]                              |
| Receipt [receipt reference]            |
| Date 02 Dec 2026 · 2:05 PM             |
| Booking [ABC12345]                     |
+----------------------------------------+
| Fare                 BDT 2,500         |
| Charges              BDT [itemised]    |
| Total paid           BDT [total]       |
| Method               [instrument]      |
+----------------------------------------+
| [ Download receipt ]                   |
+----------------------------------------+
```

The receipt is a separate document from the ticket and is issued for every
successful payment (FR-409, Should). Its amounts come from the ledger and match
the confirmation exactly.

### 7.6 Re-issued ticket (Should)

```text
+----------------------------------------+
| [!] This ticket was re-issued          |
|     The previous document is invalid.  |
+----------------------------------------+
| Current ticket  [REF]                  |
| Issued          [date and time]        |
| [ View current ticket ]                |
+----------------------------------------+
| Previous ticket: invalid               |  (1)
+----------------------------------------+
```

1. Only the current document is downloadable as valid; the old one is marked
   invalid and never presented as usable (FR-506, Should).

---

## 8. Identity and account

### 8.1 Sign in — mobile

```
+----------------------------------------+
| [Product]                              |
+----------------------------------------+
| Sign in                                |
|                                        |
| Mobile or email                        |
| [________________________________]     |
| Password                        [Show] |
| [________________________________]     |
|                                        |
| [            Sign in            ]      |
|                                        |
| [ Forgot password? ]                   |
|                                        |
| New here?  [ Create account ]          |
+----------------------------------------+
```

Errors are inline and generic: "The details do not match an account" never
reveals whether the identifier exists.

### 8.2 Register and verify

```
+----------------------------------------+
| Create account                         |
+----------------------------------------+
| Mobile or email                        |
| [________________________________]     |
|                                        |
| [ ] I agree to the privacy notice      |  (1)
|                                        |
| [        Send code              ]      |
+----------------------------------------+

+----------------------------------------+
| Check your messages                    |
+----------------------------------------+
| We sent a one-time code to [masked].   |
|                                        |
| [ Enter the code                  ]    |  (2)
|                                        |
| [        Verify and continue    ]      |
|                                        |
| Resend in 00:28                        |  (3)
| [ Use a different number ]             |
+----------------------------------------+
```

1. Consent is explicit, versioned and not pre-checked (FR-901).
2. The identifier is masked and the code is a single paste-friendly field. Code
   length follows the SMS provider; segmented boxes are used only if a fixed
   length is confirmed (Q-22).
3. Resend is throttled and the wait is visible (FR-109). Paste is enabled.

### 8.3 Profile and privacy

```
+----------------------------------------+
| Profile                                |
+----------------------------------------+
| [ Name ]                               |
| [ Mobile ]                             |
| [ Email ]                              |
| [ Save changes ]                       |
+----------------------------------------+
| Consent                                |
| [Purpose] · v[version] · [date]  [x]   |  (1)
| [Purpose] · v[version] · [date]  [ ]   |
+----------------------------------------+
| Your data                              |
| [ Export my data ]                     |  (2)
| [ Delete my account ]                  |
+----------------------------------------+
```

1. Consent rows are a history, not a settings toggle; changing one records a new
   event.
2. Export and deletion open request screens that explain scope and retention
   before submission (FR-902, FR-903).

### 8.4 Staff sign-in — TOTP

```text
+----------------------------------------+
| Staff sign in                          |
+----------------------------------------+
| Step 2 of 2                            |
|                                        |
| Enter the code from your authenticator |
| [ ________________________________ ]   |
|                                        |
| [ Verify ]                             |
| [ Use a different account ]            |
+----------------------------------------+
```

1. TOTP follows the password step; it is required for Operator and Admin
   (FR-108).
2. The code field accepts paste and is not split into boxes of an assumed length.
3. A wrong or expired code gives a generic failure and a retry; repeated failures
   are throttled (FR-109).
4. There is no "remember this device" control unless a separate decision
   authorises one.

### 8.5 Session expired and access denied

```text
Session expired (FR-105):

+----------------------------------------+
| Your session has expired               |
| Sign in to continue.                   |
| If your seat hold is still active,     |
| your booking will be here when you     |
| return.                                |
| [ Sign in ]      [ Back to search ]    |
+----------------------------------------+
```

```text
Access denied (FR-107, FR-110):

+----------------------------------------+
| You do not have access to this page    |
| If you think this is a mistake,        |
| contact your administrator.            |
| [ Go to home ]                         |
+----------------------------------------+
```

1. Sign-in returns the user to the original route; the return path is preserved.
2. The session message does not promise a booking that may already have expired.
3. Access-denied does not reveal whether the requested record exists, and the
   attempt is audited.

### 8.6 Reset password

```text
Request (FR-104):

+----------------------------------------+
| Reset password                         |
| Mobile or email                        |
| [ ________________________________ ]   |
| [ Send reset link ]                    |
+----------------------------------------+
| If an account exists, a reset link     |
| will be sent.                          |
+----------------------------------------+
```

```text
Set a new password (FR-104):

+----------------------------------------+
| Choose a new password                  |
| [ New password              [Show] ]   |
| [ Confirm password          [Show] ]   |
| [ Save password ]                      |
+----------------------------------------+
```

1. The request response is neutral whether or not the identifier exists.
2. The reset token is single-use; success revokes other sessions.
3. Paste is enabled and the password is never echoed unmasked by default.

---

## 9. Operator screens

### 9.1 Booking lookup

```
+----------------+---------------------------------------------------------------+
| Ops            |  Booking lookup                                               |
| > Bookings     |                                                               |
|   Notifications|  [ Reference, mobile or email        ]        [ Find ]        |
|   Catalogue    |                                                               |
|                |  Results                                                      |
|                |  [Ref]   [Name]   [Date]   [Status]   [Payment]   [Open]      |
+----------------+---------------------------------------------------------------+
```

| State | Presentation |
| --- | --- |
| Loading | Table skeleton |
| Empty | "No bookings match." Check the reference or search by mobile |
| Error | "Lookup unavailable." Retry; do not show a partial, unexplained list |
| Success | Matching rows with status and payment state |

### 9.2 Booking detail and support actions

```
+----------------+---------------------------------------------------------------+
| Ops            |  [ABC12345]  Confirmed                    [Add note]          |
| > Bookings     |---------------------------------------------------------------|
|   Notifications|  Journey        Passengers      Payment       Ticket          |
|   Catalogue    |  [Origin]       [Name] 03       PAID          ISSUED          |
|                |  [Destination]  [Name] 04       BDT 2,500     [View]          |
|                |---------------------------------------------------------------|
|                |  Event history                                                |
|                |  02 Dec 14:01  PENDING_HOLD -> AWAITING_PAYMENT  USER         |
|                |  02 Dec 14:04  AWAITING_PAYMENT -> PAID          PAYMENT      |
|                |  02 Dec 14:05  PAID -> CONFIRMED                 SYSTEM       |
|                |---------------------------------------------------------------|
|                |  [ Retry fulfilment ]   [ Retry notification ]                |  (1)
+----------------+---------------------------------------------------------------+
```

1. Retry actions appear only when the corresponding failure exists. Fare,
   availability and confirmed-booking edits never appear (FR-707).

### 9.3 Notifications and catalogue

```
+----------------+---------------------------------------------------------------+
| Ops            |  Failed notifications                                         |
|   Bookings     |  [Channel] [Booking] [Attempts] [Last error] [Retry]          |
| > Notifications|                                                               |
|   Catalogue    |---------------------------------------------------------------|
|                |  Catalogue sync                                               |
|                |  Last sync: 02 Dec 14:00   Status: OK   [Refresh now]         |
+----------------+---------------------------------------------------------------+
```

The refresh action is idempotent and reports the resulting state, not just
"requested".

---

## 10. Admin screens

### 10.1 Accounts and roles

```
+----------------+---------------------------------------------------------------+
| Admin          |  Accounts                              [ + New account ]      |
| > Accounts     |  [ Search name, email or mobile ]                             |
|   Roles        |---------------------------------------------------------------|
|   Config       |  Name       Role      Status    Last sign-in    Action        |
|   Audit        |  [Name]     Admin     Active    02 Dec 2026     [Open]        |
|   Recon.       |  [Name]     Operator  Disabled  28 Nov 2026     [Open]        |
+----------------+---------------------------------------------------------------+
```

Role change dialog:

```
+----------------------------------------+
| Change role                            |
+----------------------------------------+
| Account   [Name]                       |
| Current   Operator                     |
| New       [ Admin v ]                  |  (1)
|                                        |
| This grants access to accounts, roles, |
| configuration and audit.               |  (2)
| Role changes take effect on the next   |
| request. Revoking a role ends that     |
| user's privileged sessions.            |
+----------------------------------------+
| [ Cancel ]          [ Save change ]    |
+----------------------------------------+
```

1. The before/after is explicit.
2. The consequence is stated in access terms, not just a role name. Saving writes
   an audit entry (FR-805).

### 10.2 Configuration

```
+----------------+---------------------------------------------------------------+
| Admin          |  Configuration                                                |
|   Accounts     |  [ Search key ]                                               |
|   Roles        |---------------------------------------------------------------|
| > Config       |  Key                  Value                 Updated           |
|   Audit        |  [config key]         [value]               [date]  [Edit]    |
|   Recon.       |  [config key]         [value]               [date]  [Edit]    |
|                |  [secret key]         Managed externally    --      [ ]       |  (1)
+----------------+---------------------------------------------------------------+
```

1. Secrets are never displayed or editable here; the row states where they live
   (FR-803, NFR-104).

### 10.3 Audit log

```
+----------------+---------------------------------------------------------------+
| Admin          |  Audit log                                                    |
|   Accounts     |  [ Actor ] [ Action ] [ From ] [ To ]        [ Search ]       |
|   Roles        |---------------------------------------------------------------|
|   Config       |  Time             Actor     Action        Target              |
| > Audit        |  02 Dec 14:20     [Admin]   role.change   [Account]           |
|   Recon.       |  02 Dec 14:02     [Ops]     note.add      [Booking]           |
|                |---------------------------------------------------------------|
|                |  Before / After                                               |
|                |  role: Operator  ->  Admin                                    |
+----------------+---------------------------------------------------------------+
```

There is no delete or edit control on this screen by design (FR-806).

### 10.4 Reconciliation

```
+----------------+---------------------------------------------------------------+
| Admin          |  Reconciliation                                               |
|   Accounts     |  Settlement date [ 02 Dec 2026 ]        [ Compare ]           |
|   Roles        |---------------------------------------------------------------|
|   Config       |  Ledger total        BDT [x]                                  |
|   Audit        |  Settled total       BDT [y]                                  |
| > Recon.       |  Difference          BDT [x-y]                                |
|                |---------------------------------------------------------------|
|                |  Differences                                                  |
|                |  [Booking]  [Amount]  [Cause]  [Status]                       |
+----------------+---------------------------------------------------------------+
```

If the settlement report is unavailable, the screen says so and does not render a
zero difference (NFR-403).

---

## 11. State gallery

These patterns repeat across screens; they are specified once.

### 11.1 Loading

```
+----------------------------------------+
| [============================]         |  <- skeleton line
| [==================]                   |
|                                        |
| [==========]  [==========]             |
|                                        |
| [        Cancel loading?         ]     |  <- only for long operations
+----------------------------------------+
```

- Content skeletons preserve layout to avoid shift (NFR-203).
- The action that triggered loading becomes busy; unrelated actions stay usable.
- Long operations state what is happening and offer a safe exit.

### 11.2 Empty

```
+----------------------------------------+
|              [ icon ]                  |
|                                        |
|   No [thing] yet                       |
|   [Why, and what to do next]           |
|                                        |
|   [ Primary next action ]              |
+----------------------------------------+
```

Empty is never a bare table with zero rows.

### 11.3 Error

```
+----------------------------------------+
| [!]  [What went wrong]                 |
|                                        |
|  [What it means for you]               |
|  [What to do next]                     |
|                                        |
|  Reference: [REF]                      |  <- when support may be needed
|  [ Retry ]   [ Back ]                  |
+----------------------------------------+
```

- Errors name the problem, not an internal code.
- Passenger input is preserved.
- A reference is shown only when it helps support find the case.

### 11.4 Success

```
+----------------------------------------+
| [check]  [What succeeded]              |
|                                        |
|  [What happens next]                   |
|                                        |
|  [ Primary next action ]               |
|  [ Secondary action ]                  |
+----------------------------------------+
```

Success is persistent, not a transient toast, for anything that changes money,
seats or access.

### 11.5 Inline validation

```
+----------------------------------------+
| Mobile *                               |
| [ 017_____________________________ ]   |
| [!] Enter a mobile number in the       |
|     format 01XXXXXXXXX.                |
+----------------------------------------+
```

- The error sits with the field and is referenced by `aria-describedby`.
- The summary at the top links to the field (WCAG 3.3.1).

---

## 12. Responsive behaviour summary

| Screen | < 768 px | ≥ 768 px |
| --- | --- | --- |
| Search | Single column | Search card + reassurance panel |
| Results | Cards | Table rows |
| Seat map | Horizontal scroll inside container; list view | Full coach width |
| Passenger details | One passenger per screen section | Two-column fields, one passenger per card |
| Review | Summary stacked; pay button sticky at bottom | Summary left, pay panel right |
| Booking detail | Tabs | Tabs, wider panels |
| Ops/Admin | Drawer navigation; tables become stacked rows | Fixed sidebar; tables |
| Ticket / receipt | Full-width card; QR scales | Centred card, max 480 px |
| Re-issued ticket | Stacked status then current document | Status and current document side by side |
| Peak queue | Centred status card, no navigation pressure | Centred card, max 480 px |
| TOTP | Single field, numeric keyboard | Single field |
| Session / access denied | Full page or modal | Dialog or page |

---

## 13. Accessibility notes per screen

Detailed requirements are in [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) §8.

| Screen | Specific obligation |
| --- | --- |
| Search | Labelled selects; date entry works by keyboard and typing |
| Results | Availability status announced as text, not colour; table headers associated |
| Seat map | Equivalent list view; keyboard grid navigation; `aria-pressed` on seats; no drag-only interaction |
| Passenger details | Error summary with links; no placeholder-only labels; autocomplete tokens |
| Review | Total and charges readable in a logical order; busy state announced |
| Payment return | Status messages in a live region; no auto-redirect that steals focus |
| Confirmation | Focus moves to the success heading; reference is selectable text |
| Cancellation | Dialog traps focus correctly and returns it to the trigger |
| Peak queue | State changes announced in a polite live region; no focus stealing |
| Receipt / re-issued ticket | Current vs invalid conveyed by text; PDF is a real text document |
| TOTP | `autocomplete="one-time-code"`, paste allowed, numeric input mode |
| Session / access denied | Dialog focus management; return path announced |
| Admin tables | Sortable headers announce `aria-sort`; row actions have accessible names |
| Audit diff | Before/after conveyed as text, not colour-only strikethrough |

---

## 14. Related documents

- [`USER_FLOWS.md`](USER_FLOWS.md) — journeys, navigation, states
- [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md) — tokens, components, accessibility
- [`../decisions/ADR-0005-mvp-ui-defaults.md`](../decisions/ADR-0005-mvp-ui-defaults.md) — UI defaults for unresolved inputs
- [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md)
