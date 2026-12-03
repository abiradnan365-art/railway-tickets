# Design System — Railway Ticket Booking System

**Status:** Approved — 2026-12-03
**Stage:** 6 (UI/UX Design)
**Date:** 2026-12-03
**Version:** 0.1 (proposal)
**Scope:** Tokens, components and accessibility rules for the MVP. No frontend
components are implemented in this stage.

---

## 1. Purpose

This document is the contract between design and implementation. It defines the
vocabulary — colour, type, spacing, states, components — so that screens are
assembled rather than improvised.

It is **not** a component library and contains no code. The implementing stack is
not yet chosen (Q-18), so every rule here is framework-neutral.

---

## 2. Principles

1. **Clarity before decoration.** A passenger under time pressure needs the
   fare, the time and the next action, in that order.
2. **The interface never overclaims.** "Payment received — confirming" is not
   "confirmed". A hold is not a seat. A request is not a refund.
3. **One primary action per screen.** Everything else is secondary or tertiary.
4. **Accessible by construction.** Contrast, focus, labels and keyboard paths are
   part of the component definition, not a later audit.
5. **Calm under failure.** Errors preserve input, name the problem and offer a
   next step. No blame, no dead ends.
6. **No invented urgency.** The only countdown is the real provider hold.
7. **Fast by default.** System fonts, SVG icons, no decorative hero imagery on
   transactional routes (NFR-203, NFR-204).

---

## 3. Token architecture

Three layers, each depending only on the layer below:

| Layer | Example | Rule |
| --- | --- | --- |
| **Primitive** | `neutral.900`, `blue.600` | Raw values; never used directly in a component |
| **Semantic** | `color.text.primary`, `color.action.primary` | Named by role; this is what components consume |
| **Component** | `button.primary.bg` | Optional aliases for a single component; must reference semantic tokens |

Token names are documented as `group.name.role`. Implementations may expose them
as CSS custom properties or platform constants; the names are the contract.

---

## 4. Colour

### 4.1 Primitive palette

| Token | Value | Use |
| --- | --- | --- |
| `neutral.0` | `#FFFFFF` | Page background |
| `neutral.50` | `#F4F6F8` | Subtle surface, table stripes, disabled surface |
| `neutral.100` | `#E6EAEE` | Disabled control background |
| `neutral.300` | `#C9D2DA` | Decorative divider only — not a control boundary |
| `neutral.500` | `#6B7C89` | Strong border, control boundary |
| `neutral.600` | `#5F6F7C` | Muted text |
| `neutral.700` | `#4A5A68` | Secondary text |
| `neutral.900` | `#14212B` | Primary text, inverse surface |
| `blue.600` | `#0B5FA5` | Primary action, link, focus ring |
| `blue.700` | `#094C84` | Primary action hover |
| `blue.50` | `#EAF2FB` | Informational surface |
| `green.700` | `#1E7A46` | Success |
| `green.50` | `#E8F5EE` | Success surface |
| `amber.800` | `#8A5A00` | Warning |
| `amber.50` | `#FFF4E5` | Warning surface |
| `red.700` | `#B3261E` | Danger, destructive action |
| `red.50` | `#FDECEA` | Error surface |

The palette is intentionally small. A booking interface needs one accent, four
statuses and a neutral ramp; anything more becomes a decision nobody can apply
consistently.

### 4.2 Semantic tokens

| Token | Value | Notes |
| --- | --- | --- |
| `color.bg.default` | `neutral.0` | |
| `color.bg.subtle` | `neutral.50` | |
| `color.bg.inverse` | `neutral.900` | |
| `color.bg.disabled` | `neutral.100` | |
| `color.text.primary` | `neutral.900` | |
| `color.text.secondary` | `neutral.700` | |
| `color.text.muted` | `neutral.600` | |
| `color.text.inverse` | `neutral.0` | |
| `color.text.link` | `blue.600` | Underlined in body text |
| `color.text.disabled` | `neutral.700` | Deliberately still legible |
| `color.border.decorative` | `neutral.300` | Dividers only |
| `color.border.strong` | `neutral.500` | Inputs, cards with boundaries |
| `color.action.primary` | `blue.600` | |
| `color.action.primaryHover` | `blue.700` | |
| `color.action.primaryText` | `neutral.0` | |
| `color.action.danger` | `red.700` | Destructive only |
| `color.status.success` | `green.700` | Text and icon |
| `color.status.successBg` | `green.50` | |
| `color.status.warning` | `amber.800` | |
| `color.status.warningBg` | `amber.50` | |
| `color.status.danger` | `red.700` | |
| `color.status.dangerBg` | `red.50` | |
| `color.status.info` | `blue.600` | |
| `color.status.infoBg` | `blue.50` | |
| `color.focus.ring` | `blue.600` | 2 px ring, 2 px offset |

### 4.3 Measured contrast

Ratios are computed from the hex values above using the WCAG 2.2 relative
luminance formula. **Text pairs must be ≥ 4.5:1; large text and UI boundaries
≥ 3:1** ([WCAG 2.2, 1.4.3 and 1.4.11](https://www.w3.org/TR/WCAG22/)).

| Foreground | Background | Ratio | Use | Verdict |
| --- | --- | --- | --- | --- |
| `#14212B` | `#FFFFFF` | 16.38:1 | Primary text | Pass |
| `#4A5A68` | `#FFFFFF` | 7.11:1 | Secondary text | Pass |
| `#5F6F7C` | `#FFFFFF` | 5.18:1 | Muted text | Pass |
| `#14212B` | `#F4F6F8` | 15.12:1 | Text on subtle surface | Pass |
| `#4A5A68` | `#F4F6F8` | 6.56:1 | Secondary on subtle surface | Pass |
| `#FFFFFF` | `#0B5FA5` | 6.57:1 | Primary button label | Pass |
| `#FFFFFF` | `#094C84` | 8.83:1 | Primary hover label | Pass |
| `#FFFFFF` | `#1E7A46` | 5.35:1 | Success button label | Pass |
| `#FFFFFF` | `#8A5A00` | 5.93:1 | Warning button label | Pass |
| `#FFFFFF` | `#B3261E` | 6.54:1 | Danger button label | Pass |
| `#0B5FA5` | `#FFFFFF` | 6.57:1 | Link | Pass |
| `#1E7A46` | `#FFFFFF` | 5.35:1 | Success text | Pass |
| `#8A5A00` | `#FFFFFF` | 5.93:1 | Warning text | Pass |
| `#B3261E` | `#FFFFFF` | 6.54:1 | Error text | Pass |
| `#1E7A46` | `#E8F5EE` | 4.77:1 | Success text on success surface | Pass |
| `#8A5A00` | `#FFF4E5` | 5.45:1 | Warning text on warning surface | Pass |
| `#B3261E` | `#FDECEA` | 5.72:1 | Error text on error surface | Pass |
| `#0B5FA5` | `#EAF2FB` | 5.82:1 | Info text on info surface | Pass |
| `#4A5A68` | `#E6EAEE` | 5.88:1 | Disabled label | Pass (exempt, but legible) |
| `#6B7C89` | `#FFFFFF` | 4.31:1 | Control border | Pass (≥ 3:1) |
| `#6B7C89` | `#F4F6F8` | 3.98:1 | Control border on surface | Pass (≥ 3:1) |
| `#C9D2DA` | `#FFFFFF` | 2.92:1 | Decorative divider | **Not** for controls |
| `#0B5FA5` | `#FFFFFF` | 6.57:1 | Focus ring | Pass (≥ 3:1) |

`neutral.300` is explicitly restricted to decoration. A control boundary using
it would fail 1.4.11, which is the most common contrast failure in booking forms.

### 4.4 Colour rules

- Status is never conveyed by colour alone. Every status pill carries text and
  an icon or shape (1.4.1).
- Seat states use symbol plus label, not just fill: free, selected, unavailable.
- Links in body text are underlined, not colour-only.
- Disabled controls keep readable labels and explain why when the reason is not
  obvious.
- Destructive red is reserved for irreversible actions, not validation errors.

---

## 5. Typography

### 5.1 Family

| Token | Value | Reason |
| --- | --- | --- |
| `font.family.sans` | `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans Bengali", Arial, sans-serif` | No webfont request; preserves LCP and works offline (NFR-203, NFR-204) |
| `font.family.mono` | `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` | References and codes only |

`"Noto Sans Bengali"` is included as a fallback for the future Bangla interface
(NFR-706); it is not downloaded in the MVP.

### 5.2 Scale

| Token | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| `type.caption` | 12 / 16 px | 400 | Timestamps, legal notes |
| `type.bodySm` | 14 / 20 px | 400 | Secondary text, table cells |
| `type.body` | 16 / 24 px | 400 | Default body, form labels |
| `type.bodyStrong` | 16 / 24 px | 600 | Emphasis, totals |
| `type.lead` | 18 / 28 px | 400 | Introductory paragraph |
| `type.h3` | 22 / 28 px | 600 | Section heading |
| `type.h2` | 28 / 36 px | 600 | Page section |
| `type.h1` | 36 / 44 px | 700 | Page title (28 / 36 px below 768 px) |

Rules:

- Body text is never below 16 px on mobile; 14 px is reserved for secondary text.
- Line length is 60–75 characters; the reading measure is 720 px.
- Numbers that are compared — fares, totals, times — use tabular figures.
- Headings are semantic (`h1`…`h3`), not styled paragraphs. One `h1` per page.
- Text is never rendered as an image.

---

## 6. Spacing, shape and elevation

### 6.1 Spacing

A 4 px base scale. Only these steps are allowed:

| Token | Value | Typical use |
| --- | --- | --- |
| `space.1` | 4 px | Icon gap, tight inline |
| `space.2` | 8 px | Label to input |
| `space.3` | 12 px | Inside compact controls |
| `space.4` | 16 px | Default component padding |
| `space.5` | 20 px | Card padding (mobile) |
| `space.6` | 24 px | Section gap, card padding (desktop) |
| `space.8` | 32 px | Between sections |
| `space.10` | 40 px | Page top spacing |
| `space.12` | 48 px | Large separation |
| `space.16` | 64 px | Hero/page section |

### 6.2 Radius and border

| Token | Value | Use |
| --- | --- | --- |
| `radius.sm` | 4 px | Inputs, small controls |
| `radius.md` | 8 px | Cards, dialogs |
| `radius.lg` | 12 px | Large surfaces |
| `radius.full` | 999 px | Pills, avatars |
| `border.thin` | 1 px | Default |
| `border.strong` | 2 px | Selected state, focus |

### 6.3 Elevation

| Token | Value | Use |
| --- | --- | --- |
| `elevation.0` | none | Default |
| `elevation.1` | `0 1px 2px rgba(20,33,43,0.08)` | Sticky summary, cards |
| `elevation.2` | `0 4px 12px rgba(20,33,43,0.12)` | Dropdown, popover |
| `elevation.3` | `0 12px 32px rgba(20,33,43,0.16)` | Dialog |

Elevation is not used to compensate for weak hierarchy. Most surfaces are flat
with a border.

---

## 7. Motion and layout

### 7.1 Motion

| Token | Value | Use |
| --- | --- | --- |
| `motion.fast` | 120 ms | Hover, focus, control state |
| `motion.base` | 200 ms | Panels, disclosure |
| `motion.slow` | 300 ms | Dialog enter |
| `motion.ease` | `cubic-bezier(0.2, 0, 0, 1)` | Standard easing |

- Motion never blocks interaction, never loops and never moves content the user
  is reading.
- `prefers-reduced-motion` removes non-essential transitions; state changes still
  occur instantly.
- No parallax, autoplay or attention-seeking animation on transactional screens.

### 7.2 Breakpoints and grid

| Token | Width | Columns | Gutter | Margin |
| --- | --- | --- | --- | --- |
| `bp.xs` | 320 px | 4 | 16 px | 16 px |
| `bp.sm` | 480 px | 4 | 16 px | 16 px |
| `bp.md` | 768 px | 8 | 24 px | 24 px |
| `bp.lg` | 1024 px | 12 | 24 px | 32 px |
| `bp.xl` | 1280 px | 12 | 32 px | auto |

- `container.max` 1200 px; `container.reading` 720 px.
- Mobile-first: base styles are the 320 px layout.
- At 200% zoom and 320 px width, content reflows to one column with no
  horizontal scrolling (1.4.10).
- Sticky elements never cover the focused control (2.4.11).

---

## 8. Iconography and imagery

- Icons are inline SVG, 24 × 24 px, 2 px stroke, current colour.
- An icon that carries meaning has an accessible name; a decorative icon is
  hidden from assistive technology.
- Icon-only buttons require an accessible label and a 44 × 44 px target.
- No icon is the only label for a status or action.
- No stock photography on transactional screens; it costs bytes and adds nothing
  to a booking decision (NFR-203).
- The brand logo is a placeholder until Q-UI-01 is answered.

---

## 9. Components

### 9.1 Inventory

| Component | Purpose | Variants | Key states | Requirements |
| --- | --- | --- | --- | --- |
| `SkipLink` | Jump to main content | — | focus | 2.4.1 |
| `AppHeader` | Public/passenger navigation | public, signed-in, checkout, staff | sticky | — |
| `BottomNav` | Mobile passenger navigation | 3 items | current | — |
| `SideNav` | Staff navigation | operator, admin | collapsed, current | — |
| `Button` | Action | primary, secondary, tertiary, danger; sm/md/lg | default, hover, focus, active, disabled, busy | 2.1.1, 2.5.8 |
| `IconButton` | Compact action | — | as Button | 4.1.2 |
| `Link` | Navigation | inline, standalone | visited, focus | 1.4.1 |
| `Field` | Label, hint, error wrapper | — | default, error, disabled | 3.3.1, 3.3.2, 1.3.5 |
| `TextInput` | Single-line input | text, tel, email, password, number | as Field | 1.3.5 |
| `PasswordInput` | Password with reveal | — | revealed | 3.3.8 |
| `Textarea` | Multi-line input | — | as Field | — |
| `Select` | Option choice | native, searchable | open, empty | 2.1.1 |
| `DateInput` | Travel date | text + calendar | invalid, out-of-range | 3.3.2 |
| `Checkbox` | Multiple/consent | — | checked, indeterminate, error | 2.5.8 |
| `RadioGroup` | Exclusive choice | — | selected, error | 1.3.1 |
| `Stepper` | Checkout position | 2–4 steps | current, complete | — |
| `SearchForm` | Origin, destination, date | — | invalid, busy | FR-201 |
| `JourneyCard` | Result on mobile | — | — | FR-202 |
| `JourneyRow` | Result on desktop | — | — | FR-202 |
| `FareBreakdown` | Fare and itemised charges | — | — | FR-203, BR-005 |
| `AvailabilityBadge` | Seats and freshness | seats, class | stale | FR-205 |
| `StatusPill` | Booking/refund state | success, warning, danger, neutral, info | — | 1.4.1 |
| `Countdown` | Hold expiry | inline, sticky | warning, expired | 2.2.1 |
| `SeatMap` | Coach seat selection | coach | selected, taken, focus | 2.1.1, 2.5.7 |
| `SeatList` | Accessible seat alternative | — | as SeatMap | 2.1.1 |
| `ClassCard` | Class-only selection | — | selected, sold out | FR-301 |
| `PassengerForm` | Schema-driven traveller fields | per passenger | error | FR-302 |
| `SummaryCard` | Review total | — | — | FR-305 |
| `Alert` | Inline message | info, success, warning, error | — | 4.1.3 |
| `Dialog` | Confirmation, quote | sm, md | open, busy | 2.1.2, 3.3.4 |
| `Toast` | Non-critical notice | — | — | 4.1.3 |
| `Tabs` | Read-only sections | — | selected | — |
| `Table` | Results, audit, accounts | sortable | empty, loading | 1.3.1 |
| `Pagination` | Paged lists | — | current | — |
| `Skeleton` | Loading placeholder | text, card, table | — | — |
| `EmptyState` | Explain absence | — | — | — |
| `ErrorState` | Explain failure | — | — | 3.3.3 |
| `Timeline` | Booking event history | — | — | FR-309 |
| `AuditDiff` | Before/after values | — | — | FR-804 |
| `CopyButton` | Copy reference | — | copied | — |
| `TicketCard` | Ticket summary | — | — | FR-504 |
| `ReceiptLink` | Download payment receipt | — | — | FR-409 |
| `TicketState` | Current vs invalid document | current, invalid | — | FR-506 |
| `DuplicateBookingAlert` | Existing active booking | — | — | FR-310, BR-006 |
| `AdmissionQueue` | Peak waiting room | waiting, admitted, ended | — | NFR-504 |
| `TotpInput` | Staff second factor | — | error, locked | FR-108 |
| `SessionDialog` | Expired session | — | — | FR-105 |
| `AccessDenied` | Forbidden route | — | — | FR-107, FR-110 |
| `ConsentRow` | Versioned consent | — | granted, withdrawn | FR-901 |

### 9.2 Key component rules

**Button**

- Height 44 px (`md`), 36 px (`sm`, desktop tables only), 52 px (`lg`, primary
  mobile action).
- The label states the outcome: **Pay BDT 2,500**, **Confirm cancellation**,
  **Retry fulfilment** — never "Submit" or "OK".
- Busy state sets `aria-busy="true"`, disables further activation, and keeps the
  label visible ("Paying…").
- Destructive buttons are never the default focus target in a confirmation.

**Field and input**

- Label above the input; hint below the label; error below the input.
- Placeholder is an example, never the label.
- Required fields are marked in the label and programmatically; optional fields
  say "optional" rather than relying on the absence of a marker.
- Errors use `aria-describedby`, not colour alone, and the summary links to the
  field.
- Autocomplete tokens are set for name, tel, email and one-time code
  (1.3.5, 3.3.8).

**Date input**

- Accepts typing and calendar selection.
- Format hint is visible: `DD MMM YYYY`.
- Past dates are invalid for travel; the error says why.
- The displayed date is the travel date in Asia/Dhaka, not the browser zone.

**Seat map**

- Each seat is a button with an accessible name: "Seat 12A, window, available".
- Selected state uses `aria-pressed="true"`, not a CSS class alone.
- Arrow keys move within the coach; Enter/Space selects; Escape clears focus.
- The list view exposes the same data and actions, in DOM order.
- Dragging is never required (2.5.7).
- Sold-out and selected states are distinguishable without colour.

**Status pill**

- Always text plus icon; never a coloured dot alone.
- Labels come from the passenger-language map, not internal enums.

**Countdown**

- Displays `mm:ss` while under one hour, `h:mm:ss` above.
- Announced at start, at the warning thresholds, and at expiry — not every
  second (4.1.3).
- At expiry the control that depends on it is removed, not merely disabled.

**Dialog**

- Focus moves into the dialog, is trapped, and returns to the trigger on close.
- Escape closes unless the action is in progress.
- Title and description are programmatically associated.
- Destructive confirmation names the object and the consequence.

**Admission queue**

- The waiting room is a state, not an error page (NFR-504).
- It says the service is busy and the place is held; it never shows a fabricated
  position or estimated wait.
- It preserves the search or booking intent and retries automatically, with a
  manual retry available.
- A change of state is announced politely; the page does not refresh so
  aggressively that it adds load.
- Queue membership is not a seat guarantee.

**Receipt and ticket state**

- The receipt and the ticket are separate documents: a receipt proves payment; a
  ticket proves travel.
- A re-issued ticket marks the previous document invalid; only the current one is
  offered as valid (FR-506).
- Current versus invalid is conveyed by text and icon, not colour alone.

**Staff authentication**

- TOTP follows password verification for Operator and Admin (FR-108).
- The code field accepts paste and does not assume a fixed length in the UI.
- Failures are generic and throttled; the screen does not disclose whether the
  account exists.

**Session and access denied**

- Session expiry preserves the return path where safe; it does not promise a hold
  that may already have expired.
- Access denied is neutral about whether the target exists and offers a safe route
  home; the attempt is audited.

**Table**

- Caption or accessible name; column headers are `th` with `scope`.
- Sortable headers expose `aria-sort`.
- Below 768 px, rows become stacked definition lists; horizontal scrolling is a
  last resort and must be keyboard-scrollable.
- Empty and loading states are inside the table region, not replacing the page.

**Alert and toast**

- Alerts are inline and persistent; toasts are for non-critical confirmation
  only.
- Nothing that changes money, seats or access is communicated by a toast alone.

---

## 10. Content design

### 10.1 Voice

Plain, calm, specific. No jargon, no blame, no exclamation marks, no fake
scarcity. The passenger is trying to complete a task, not be entertained.

### 10.2 Formatting

| Item | Format | Example |
| --- | --- | --- |
| Money | `BDT` prefix, thousands separator, decimals only when needed | `BDT 1,250` · `BDT 1,250.50` |
| Date | Day, short month, year | `03 Dec 2026` |
| Time | 12-hour with AM/PM | `2:30 PM` |
| Time zone | Named only where ambiguity exists | `2:30 PM (Asia/Dhaka)` |
| Duration | Hours and minutes | `5h 30m` |
| Booking reference | Uppercase, monospace, copyable | `ABC12345` |

Money is never rounded for display in a way that differs from the charged
amount. Totals are computed from minor units and formatted once (NFR-405).

### 10.3 Labels and messages

| Context | Pattern | Example |
| --- | --- | --- |
| Primary action | Verb + object + amount where relevant | `Pay BDT 2,500` |
| Error | What happened + what it means + next step | `We could not hold these seats. They may have just been taken. Choose again.` |
| Empty | Why + next action | `No journeys operate on this date. Try another date.` |
| Success | What succeeded + what happens next | `Booking confirmed. Your ticket is being sent by email and SMS.` |
| Pending | What is happening + reassurance | `Payment received. We are issuing your ticket.` |
| Fulfilment failure after payment | What happened + automatic action | `Payment received. We could not issue your ticket. An automatic refund is in progress.` |
| Queue | Reassurance without false precision | `The service is busy. We are holding your place. Please do not refresh.` |
| Receipt | What the document proves | `Receipt for BDT 2,500. This is not your ticket.` |
| Access denied | Neutral + safe route | `You do not have access to this page.` |
| Cancellation | Consequence + amount | `Cancelling refunds BDT 2,250 to your original payment method.` |

Avoid: "Oops", "Something went wrong" as the only message, "Invalid input",
"Error 500", "Are you sure?" without naming the action.

### 10.4 Status vocabulary

Passenger-facing labels are defined in
[`USER_FLOWS.md`](USER_FLOWS.md) §8. The design system requires that internal
state names (`PENDING_HOLD`, `AWAITING_PAYMENT`, `REFUNDED`) never reach the
passenger interface. Staff screens may show the enum alongside the label where
precision helps support and audit.

---

## 11. Accessibility requirements

Target: **WCAG 2.2 Level AA** for the passenger journey (NFR-701), keyboard
operability (NFR-702) and screen-reader testing (NFR-703). Reference:
[WCAG 2.2](https://www.w3.org/TR/WCAG22/) and the
[WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/).

### 11.1 Criteria mapped to design decisions

| Criterion | Level | Design decision |
| --- | --- | --- |
| 1.3.1 Info and Relationships | A | Semantic headings, lists, tables, fieldsets; no layout tables |
| 1.3.2 Meaningful Sequence | A | DOM order matches visual order, including the seat map and its list |
| 1.3.5 Identify Input Purpose | AA | Autocomplete tokens on identity and contact fields |
| 1.4.1 Use of Color | A | Status text + icon; seat state symbol + label; underlined links |
| 1.4.3 Contrast (Minimum) | AA | Measured pairs in §4.3; no pair ships below 4.5:1 |
| 1.4.4 Resize Text | AA | Layout survives 200% text size |
| 1.4.10 Reflow | AA | One column at 320 px; no horizontal page scroll |
| 1.4.11 Non-text Contrast | AA | 3:1 control boundaries and focus indicators |
| 1.4.12 Text Spacing | AA | No fixed heights on text containers |
| 1.4.13 Content on Hover or Focus | AA | Tooltips dismissible, hoverable and persistent |
| 2.1.1 Keyboard | A | Every action reachable and operable by keyboard |
| 2.1.2 No Keyboard Trap | A | Dialogs and seat map release focus |
| 2.2.1 Timing Adjustable | A | Hold countdown is provider-defined; warn and preserve input; do not hide the limit |
| 2.4.1 Bypass Blocks | A | Skip link to main content |
| 2.4.2 Page Titled | A | Unique, descriptive page title per route |
| 2.4.3 Focus Order | A | Focus follows the task; dialogs manage focus |
| 2.4.6 Headings and Labels | AA | Descriptive headings and labels; no "click here" |
| 2.4.7 Focus Visible | AA | 2 px ring, 2 px offset, visible on all surfaces |
| 2.4.11 Focus Not Obscured | AA | Sticky headers/footers never cover the focused element |
| 2.5.7 Dragging Movements | AA | Seat selection by click/keys; no drag-only interaction |
| 2.5.8 Target Size (Minimum) | AA | 44 × 44 px targets (24 × 24 px is the floor) |
| 3.2.3 Consistent Navigation | AA | Navigation order is identical across pages |
| 3.2.4 Consistent Identification | AA | The same action has the same label everywhere |
| 3.3.1 Error Identification | A | Error text names the field and the problem |
| 3.3.2 Labels or Instructions | A | Visible labels, hints and format examples |
| 3.3.3 Error Suggestion | AA | Errors say how to fix the problem where known |
| 3.3.4 Error Prevention | AA | Review, confirmation and idempotency for payment and cancellation |
| 3.3.7 Redundant Entry | A | Do not ask for the same information twice in one flow |
| 3.3.8 Accessible Authentication | AA | Paste allowed for OTP/password; no cognitive puzzle |
| 4.1.2 Name, Role, Value | A | Native elements first; ARIA only to fill gaps |
| 4.1.3 Status Messages | AA | Payment, hold and refund changes announced via live regions |

### 11.2 Keyboard model

- Tab order follows reading order; the skip link is first.
- `Enter`/`Space` activate buttons; arrows move within radio groups, tabs and the
  seat grid.
- `Escape` closes dialogs and menus and returns focus to the trigger.
- The seat map is a composite widget: one tab stop, arrow-key navigation inside,
  explicit instructions provided before the grid.
- The mobile bottom bar is reachable after main content, not before it.

### 11.3 Screen-reader notes

- Payment state changes use a polite live region; errors use assertive only when
  they block progress.
- The countdown is not announced every second. It is announced at start, at
  warning thresholds and at expiry.
- The seat map's list alternative is not hidden from assistive technology; it is
  an equivalent path, not a fallback.
- Tables expose headers, captions and sort state.
- The audit diff reads as "role: Operator, changed to Admin", not as a visual
  strikethrough.

### 11.4 Known accessibility dependencies and risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Hosted payment page is third-party | End-to-end journey may not meet AA on that surface | Raise with provider; provide clear instructions, keyboard-safe handoff and return; record as a dependency |
| Seat map complexity | High error rate for keyboard/screen-reader users | Mandatory seat-list alternative; automated and manual tests |
| Provider-defined passenger fields | Labels may be poor or missing | Our layer supplies labels, hints and errors; never render raw provider labels without review |
| Countdown pressure | Users with cognitive or motor impairments may be rushed | Warn early, preserve input, offer restart; do not shorten the timer in the UI |
| Bangla localisation later | Layout and font metrics change | Externalised strings; 30% expansion allowance; fallback font present |

WCAG conformance is a property of the delivered journey, not of this document.
The tests in §11.5 are the evidence.

### 11.5 Verification before release

1. Automated axe (or equivalent) scan of every MVP route: zero critical or
   serious violations.
2. Manual keyboard-only run of search → booking → payment return → ticket.
3. Screen-reader run (NVDA with Chrome; VoiceOver with Safari) of the same
   journey (NFR-703).
4. 200% zoom and 320 px reflow check on search, results, passenger details,
   review and ticket.
5. Contrast check of every new colour pair; no exceptions without a recorded
   decision.
6. Error-state review: every error has a message, a field association and a next
   action.

---

## 12. Responsive and performance constraints

| Constraint | Design consequence |
| --- | --- |
| NFR-203 LCP ≤ 2.5 s p75 | No hero image on transactional routes; system fonts; skeletons reserve space |
| NFR-204 initial JS ≤ 200 KB | Components must be lightweight; no heavy date-picker or map library without justification |
| NFR-704 usable from 360 px | Mobile-first layouts; bottom navigation; stacked cards |
| NFR-705 last two browser versions | Avoid experimental CSS; progressive enhancement |
| NFR-201 search p95 ≤ 800 ms | Results render progressively; filters do not block first results |
| NFR-504 peak admission queue | Waiting-room state, not an error page; bounded, polite retries |
| NFR-707 Asia/Dhaka | All displayed times use one timezone; no browser-local conversion |

---

## 13. Localisation readiness

- All strings are externalised (NFR-706); no concatenated sentences.
- Layout allows 30% text expansion.
- Dates, times and numbers are formatted through locale-aware formatting, not
  string assembly.
- The type stack includes a Bengali fallback; the Bangla interface itself is
  post-MVP.
- Icons and status colours are language-neutral; labels are not.
- No text is embedded in images.

---

## 14. Governance

- A token is added only when an existing token cannot express the need.
- Changing a primitive colour requires re-measuring every pair in §4.3.
- A component is not "done" until its default, hover, focus, active, disabled,
  busy, error, empty and success states are specified.
- One-off colours, spacing and font sizes are defects, not local decisions.
- Accessibility findings are fixed in the component, not patched per screen.
- This document is versioned; the version increments when a token or component
  contract changes.

---

## 15. Decisions and open questions

The UI's response to unresolved inputs is fixed in
[`../decisions/ADR-0005-mvp-ui-defaults.md`](../decisions/ADR-0005-mvp-ui-defaults.md).
The table distinguishes what the UI has decided from what remains an external
fact.

| ID | Status | Decision or remaining question |
| --- | --- | --- |
| Q-UI-01 | Deferred | Neutral brand placeholder; final name, logo and palette when supplied |
| Q-UI-02 | Resolved for UI | Instruments render from the provider's enabled list; the launch set remains a provider/commercial fact |
| Q-UI-03 | Resolved for UI | Ticket service generates the scannable code; UI adds a text reference; symbology is an integration detail |
| Q-UI-04 | Resolved for MVP | English only; strings externalised; Bangla is post-MVP |
| Q-20 | MVP default | Class-only selection ships first; seat-map mode is capability-gated |
| Q-10 | Open — provider | Passenger fields render from the runtime schema; none hardcoded |
| Q-14 | Open — organisational | Operator UI is limited to FR-701…FR-707; this does not settle who employs the Operator |
| Q-18 | Open | Implementation stack affects component API shape, not the visual contract |
| Q-19 | Open — commercial | A service fee is itemised only if it exists; none is invented |
| Q-22 | Open — vendor | Code length and delivery states remain vendor-neutral |
| B-01 | Open — critical | No real provider content; go-live remains blocked |

---

## 16. Related documents

- [`USER_FLOWS.md`](USER_FLOWS.md) — journeys and state language
- [`WIREFRAMES.md`](WIREFRAMES.md) — layouts using these components
- [`../decisions/ADR-0005-mvp-ui-defaults.md`](../decisions/ADR-0005-mvp-ui-defaults.md) — UI defaults for unresolved inputs
- [`../02-requirements/REQUIREMENTS.md`](../02-requirements/REQUIREMENTS.md) — NFR-701…NFR-707
- [`../05-architecture/TECH_STACK.md`](../05-architecture/TECH_STACK.md) — stack constraints (Q-18)
