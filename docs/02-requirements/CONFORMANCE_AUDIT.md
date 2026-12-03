# Requirements Conformance Audit

**Status:** In progress — A1–A7 applied 2026-12-02; decisions 2–5 open
**Date:** 2026-12-02
**Baseline audited:** `REQUIREMENTS.md` approved 2026-12-01 (75 FR, 48 NFR)
**Trigger:** decisions taken after approval — SSLCOMMERZ (ADR-A07), in-country
hosting (ADR-A06 revision), database design (Stage 4)

---

## 1. Why this audit exists

The requirements baseline was approved on 2026-12-01. Since then three bodies of
work changed the facts underneath it:

1. A payment gateway was selected and its integration contract read
   (ADR-A07).
2. Hosting was committed to in-country storage (ADR-A06 revision).
3. A database design established inventory modes, transaction boundaries and a
   seat-occupancy model (Stage 4).

Each of those produced constraints the baseline did not anticipate. Some were
amended at the time (FR-403, FR-411, CON-010, CON-011). The rest were not, and
that is what this document finds.

**This audit itself changed no requirement text.** A1–A7 were applied to the
baseline on 2026-12-02 under the owner's direction to resolve the audit; the
exact text is recorded in §6. Decisions 2–5 remain open and are listed in §7.

### 1.1 Resolution status

| Decision | Status | Result |
| --- | --- | --- |
| 1. Approve A1–A7 | **Applied 2026-12-02** | FR-407, NFR-205 and NFR-604 amended; NFR-109, FR-314 and NFR-206 added; FR-807 retired |
| 2. NFR-303 option A or B | **Resolved 2026-12-02** | Option A applied: synchronous standby for ledger and payment records; RPO ≤ 5 minutes otherwise |
| 3. Q-DB-06 / NFR-401 | **Resolved 2026-12-02** | Literal whole-journey occupancy; NFR-401 unchanged |
| 4. NFR-604 status | **Resolved 2026-12-02** | Stays `U`; precautionary in-country commitment recorded in REQUIREMENTS §4.6 |
| 5. Owners for Q-22 / Q-DB-05 | **Resolved 2026-12-02** | Project owner owns both until a team is appointed |

## 2. Method

1. Extracted all 75 FR IDs and their priorities from `REQUIREMENTS.md`.
2. Extracted every FR ID cited in `USER_STORIES.md`.
3. Set difference → untraced requirements (§5).
4. Walked each later decision against the requirement it constrains, asking:
   does the baseline **contradict** it, **under-specify** it, or **omit** it?
5. Checked that every `U` requirement still has a live question behind it.

Reproducible with the two greps in §9.

## 3. Summary

| Severity | Count | Meaning |
| --- | --- | --- |
| **Blocking** | 2 | Release criteria cannot be evidenced until resolved |
| **Material** | 8 | Will cause rework or an unenforceable control if left |
| **Minor** | 4 | Wording, traceability, register hygiene |

| Type | Count |
| --- | --- |
| Drift — later decision contradicts or outgrows the baseline | 6 |
| Gap — later work depends on a requirement that does not exist | 6 |
| Ambiguity — requirement exists but is untestable as written | 2 |

## 4. Findings

### 4.1 Blocking

#### AUD-01 — The story coverage claim is false

**Type:** Drift · **Severity:** Blocking

`USER_STORIES.md` states: *"Every **Must** functional requirement in
`REQUIREMENTS.md` is covered by at least one story."* That was written before
the final requirement set settled. It is not true.

Eight `Must` requirements are not cited by any story: **FR-302, FR-411, FR-601,
FR-602, FR-706, FR-807, FR-905, FR-906**. Several are *semantically* implied
(for example US-01 sends an OTP, so SMS exists), but implied is not traced, and
release criterion 1 says "every Must requirement passes its acceptance
criteria". If the criteria do not exist, the criterion cannot be met — it can
only be assumed.

**Resolution:** correct the claim now (done — see §8), and close the eight gaps
in §5.2 by either adding acceptance criteria or recording a deliberate
exemption.

#### AUD-02 — NFR-401 and the segment model cannot both hold

**Type:** Drift · **Severity:** Blocking

NFR-401: *"A seat can belong to at most one confirmed booking; the database
enforces this."* The Stage 4 design permits one seat to carry two bookings on
disjoint segments, and shows that this is how the domain actually works when a
train sells intermediate legs.

Already raised as **Q-DB-06**; restated here because it is a requirement-level
conflict, not a database detail. The design recommends honouring NFR-401
literally for the MVP (whole-journey occupancy) and enabling segment reuse only
after an amendment.

**Resolution (2026-12-02):** decided literal. NFR-401 is unchanged and segment
reuse is deferred to a post-MVP amendment.

### 4.2 Material

#### AUD-03 — Residency requirement is unresolved while the design is decided

**Type:** Drift · **Severity:** Material

NFR-604 and CON-008 are still marked `U — pending legal`, but ADR-A06 now
commits the system to in-country storage and the database design places primary
data, backups and ticket artefacts there. The *design* is decided; the
*requirement* is not. That inversion is a problem: release criterion 9 ("hosting
complies with the residency decision") references a requirement that has not
been settled, so it cannot be signed off.

**Resolution (2026-12-02):** the second option. NFR-604 stays `U`, and the
precautionary commitment — in-country storage regardless of the legal outcome —
is recorded in `REQUIREMENTS.md` §4.6.

#### AUD-04 — RPO = 0 is not supported by the approved deployment

**Type:** Drift · **Severity:** Material

NFR-303 requires *"RPO = 0 for confirmed bookings and payment records."* ADR-A06
specifies a second in-country site but does not require synchronous replication,
and no document states how RPO 0 is achieved. With asynchronous replication,
RPO 0 is simply false.

**Resolution (2026-12-02):** option A applied to NFR-303 — synchronous commit
to an in-country standby for `ledger_entry` and payment records, asynchronous
replication for everything else.

#### AUD-05 — NFR-205 is untestable under the asynchronous IPN design

**Type:** Ambiguity · **Severity:** Material

NFR-205: *"A payment callback is fully processed within 5 s p95."* The approved
design acknowledges the IPN first and validates afterwards, so "processed" now
has two meanings: acknowledged, or applied to the booking. A test could pass on
one reading and fail on the other.

**Resolution:** split into two measurable statements (§6, A2).

#### AUD-06 — Refund idempotency is asserted in a story but absent from requirements

**Type:** Gap · **Severity:** Material

US-11 says a repeated cancellation "is idempotent and creates no second refund".
FR-407 says only that refunds are issued and recorded. The database design adds
a unique `provider_refund_trans_id` — an implementation control with no
requirement behind it. Controls without requirements get removed by whoever
finds them inconvenient.

**Resolution:** amend FR-407 (§6, A1).

#### AUD-07 — Nothing requires reconciliation with the provider

**Type:** Gap · **Severity:** Material

The two-transaction booking flow creates a deliberate window between "booking
created" and "hold recorded". The design closes it with an orphan-recovery job,
but the baseline only requires hold *expiry* (FR-304). If the recovery job is
never built, the system still satisfies every approved requirement while slowly
accumulating bookings the provider does not know about.

**Resolution:** add FR-314 (§6, A5).

#### AUD-08 — Catalogue staleness is unbounded

**Type:** Gap · **Severity:** Material

FR-205 bounds the age of *availability* shown to a passenger. No requirement
bounds the age of the catalogue — stations, trains, schedules, coaches. The
design carries `provider_sync_state` and a sync job, with nothing in the
baseline requiring either.

**Resolution:** add NFR-206 (§6, A6).

#### AUD-09 — Gateway credential exposure is an architecture note, not a requirement

**Type:** Gap · **Severity:** Material

ADR-A07 and `SYSTEM_ARCHITECTURE.md` §7 require that `store_passwd` never reaches logs,
because SSLCOMMERZ sends credentials in query strings. No NFR states this.
Security controls that exist only in a design document are the first thing lost
when delivery gets tight.

**Resolution:** add NFR-109 (§6, A4).

#### AUD-10 — Residency scope excludes backups, logs and traces by silence

**Type:** Ambiguity · **Severity:** Material

NFR-604 says personal data "is stored within Bangladesh" without defining
*stored*. Backups and derived stores plainly count; logs and traces are
genuinely unclear and are the subject of Q-15a. The design assumes the strict
reading.

**Resolution:** amend NFR-604 to state its scope explicitly (§6, A3), with the
log/trace question left to Q-15a.

### 4.3 Minor

#### AUD-11 — FR-807 is a tautology

**Type:** Ambiguity · **Severity:** Minor

*"An Admin cannot read stored payment credentials, because none are stored."*
The requirement restates FR-411 and can never fail a meaningful test. It
inflates the baseline without adding a control.

**Resolution:** retire FR-807 with a note pointing at FR-411. IDs are not
reused.

#### AUD-12 — SMS and email providers are undetermined with no owner

**Type:** Gap · **Severity:** Minor

EI-03 and EI-04 are marked "Undetermined". No register entry exists, so nobody
owns the decision. FR-601/FR-602 depend on it.

**Resolution:** add Q-22 to the register (done — see §8); owner: project owner
until a team is appointed.

#### AUD-13 — FR-410 depends on an unowned question

**Type:** Gap · **Severity:** Minor

FR-410 requires reconciliation against "the provider's settlement report", but
whether such a report exists, and at what granularity, is Q-DB-05 — recorded in
the database document, not the project register.

**Resolution:** register Q-DB-05 at project level (done — see §8); owner:
project owner.

#### AUD-14 — A-03 is treated as settled by later work

**Type:** Drift · **Severity:** Minor

Assumption A-03 ("we are the merchant of record") is still an assumption, but
ADR-A07 and the refund RACI both proceed as though it were confirmed. Q-19 is
open and only the distributor contract can close it.

**Resolution:** no change to text; keep A-03 flagged. If the contract makes us a
facilitator, the refund model and possibly the licensing position change.

## 5. Traceability audit

### 5.1 Untraced requirements

19 of 76 rows are not cited by any story. Four are `Won't` and one is retired, so
neither group needs a story by design.

| Requirement | Priority | Verdict |
| --- | --- | --- |
| FR-302 passenger details | Must | Implied by US-08/US-10; **needs explicit AC** |
| FR-314 reconciliation | Must | **Uncovered** — new requirement (A5); story needed |
| FR-411 no card data | Must | Implied by US-13; **needs explicit AC** (negative requirement) |
| FR-601 transactional email | Must | Implied by US-17; **needs explicit AC** |
| FR-602 SMS OTP and link | Must | Implied by US-01/US-17; **needs explicit AC** |
| FR-706 Operator cannot assign roles | Must | **Uncovered** |
| FR-807 tautology | Retired | **Retired 2026-12-02** (A7 applied) — no coverage needed |
| FR-905 health endpoints | Must | **Uncovered** — operational, needs an AC or exemption |
| FR-906 audit financial actions | Must | Partially in US-21 (roles only); **extend AC** |
| FR-106 profile editing | Should | Uncovered |
| FR-206 journey detail | Should | Uncovered |
| FR-310 duplicate booking prevention | Should | Uncovered |
| FR-506 ticket re-issue | Should | Uncovered |
| FR-803 admin configuration | Should | Uncovered |
| FR-907 breach workflow | Should | Uncovered |
| FR-313, FR-412, FR-605, FR-908 | Won't | Excluded by design — no story needed |

### 5.2 What this means for release

Release criterion 1 requires every `Must` requirement to pass its acceptance
criteria. Eight `Must` requirements currently have no criteria to pass. Either
they get criteria, or the criterion is amended to "every Must requirement is
either covered by an acceptance test or recorded as an exemption with a
reason". The second is honest; the first is better.

## 6. Amendments

A1–A7 were applied to `REQUIREMENTS.md` on 2026-12-02 and are recorded here so
the change is traceable. A8 remains open.

| ID | Requirement | Text as applied | Status |
| --- | --- | --- | --- |
| **A1** | FR-407 | "Cancellation refunds are issued through the payment port and recorded in the ledger. A repeated refund request for the same booking and reason returns the existing refund and never creates a second one." | Applied |
| **A2** | NFR-205 | "An IPN is acknowledged within 500 ms p95; a verified payment outcome is applied to the booking within 5 s p95 of the validation response." | Applied |
| **A3** | NFR-604 | "Confidential and restricted personal data is stored within Bangladesh. Storage includes primary data, backups, ticket artefacts and any derived store containing personal data; logs and traces containing personal data are covered subject to Q-15a." | Applied (still `U`) |
| **A4** | NFR-109 (new) | "Payment provider credentials and secrets are never written to logs, traces, error reports or support tooling; outbound request URLs are redacted before any diagnostic capture." | Applied |
| **A5** | FR-314 (new) | "The system reconciles its booking and hold state against the provider on a schedule and resolves orphaned bookings without manual intervention, recording each resolution in the audit log." | Applied |
| **A6** | NFR-206 (new) | "Catalogue data — stations, trains, schedules, coaches and fares — is no older than the configured sync interval, and its staleness is exposed as a health signal." | Applied |
| **A7** | FR-807 | Retired; FR-411 covers it. ID not reused. | Applied |
| **A8** | NFR-303 | Option A: "RPO = 0 for ledger entries and payment records (synchronous in-country standby); RPO ≤ 5 minutes for all other data." Option B: "RPO ≤ 5 minutes for all data." | Applied (option A) |

## 7. Decisions required

| # | Decision | Blocks | Status |
| --- | --- | --- | --- |
| 1 | Approve A1–A7, or amend them | Requirements closure | **Applied 2026-12-02** |
| 2 | Choose NFR-303 option A or B | Deployment design (AUD-04) | **Resolved — option A** |
| 3 | Decide Q-DB-06 / NFR-401 | Inventory model (AUD-02) | **Resolved — literal occupancy** |
| 4 | Decide whether NFR-604 becomes `C` or stays `U` as a precautionary commitment | Release criterion 9 (AUD-03) | **Resolved — stays `U`, commitment recorded** |
| 5 | Assign owners for Q-22 (SMS/email) and Q-DB-05 (settlement reports) | EI-03/04, FR-410 | **Resolved — project owner** |

## 8. Corrected in place during this audit

| Change | Reason |
| --- | --- |
| `USER_STORIES.md` coverage claim replaced with the accurate statement and a pointer to §5.1 | It was false (AUD-01) |
| Register: Q-22 (SMS/email provider), Q-23 (RPO strategy) added | Unowned dependencies (AUD-12, AUD-04) |
| Register: Q-DB-01…06 promoted from document-level to project register | AUD-13 |
| A1–A7 applied to `REQUIREMENTS.md`; NFR-303 amended under option A; Q-DB-06 resolved literal | Owner decision 2026-12-02 |

Earlier findings changed requirement text; this table records exactly which.
Statuses were promoted only where the owner decided.

## 9. Reproducing the traceability check

```powershell
$req = Get-Content docs\02-requirements\REQUIREMENTS.md -Raw
$stories = Get-Content docs\02-requirements\USER_STORIES.md -Raw
$ids = [regex]::Matches($req,'\| (FR-\d{3}) \|') | ForEach-Object { $_.Groups[1].Value }
$covered = [regex]::Matches($stories,'FR-\d{3}') | ForEach-Object { $_.Value }
$ids | Where-Object { $covered -notcontains $_ }
```

## 10. What this audit does not cover

- NFRs against stories (stories cite FRs; NFR verification is a test-plan
  concern, not a story concern).
- Architecture ADRs A01–A10, which are now `Accepted` and outside the scope of
  this requirements audit.
- Whether the requirements are the *right* product. This checks consistency,
  not desirability.
