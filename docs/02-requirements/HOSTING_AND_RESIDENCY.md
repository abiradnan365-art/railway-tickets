# Hosting and Data Residency

**Status:** Approved as analysis — hosting decision still open (Q-15)
**Stage:** 2
**Answers:** Q-15 (hosting vs data protection and residency)
**Date:** 2026-12-01

---

## 1. Verified facts

| ID | Fact | Source |
| --- | --- | --- |
| H-01 | The Personal Data Protection Ordinance, 2025 (Ordinance No. 61 of 2025) was issued on 6 November 2025 and is in force. | [Digital Policy Alert](https://digitalpolicyalert.org/change/18756-personal-data-protection-ordinance-2025-ordinance-no-61-of-2025), [bdlaws act 1574](https://bdlaws.minlaw.gov.bd/act-1574.html) |
| H-02 | The Ordinance classifies personal data into four categories: public/open, internal, confidential and restricted. **Confidential and restricted personal data must be stored within Bangladesh's jurisdiction.** Internal and confidential data may be transferred abroad with consent or for contractual purposes, but only to countries with appropriate standards; large volumes of sensitive data require prior Authority permission. | [Mahbub & Co. analysis, Oct 2025](https://mahbub-law.com/key-highlights-of-the-personal-data-protection-ordinance-2025-for-businesses/) |
| H-03 | "Confidential personal data" includes financial, health, biometric and real-time location data. | [Mahbub & Co. analysis](https://mahbub-law.com/key-highlights-of-the-personal-data-protection-ordinance-2025-for-businesses/) |
| H-04 | The Ordinance carries an 18-month compliance window and was reported to be amended in February 2026, with a revised text published in March 2026 still under parliamentary consideration. | [Business compliance note](https://bd-scl.com/insights/personal-data-protection-ordinance-2025-compliance.html), [CCIA briefing](https://ccianet.org/wp-content/uploads/2026/04/CCIA-Views-on-Bangladeshs-Personal-Data-Protection-Ordinance.pdf) |
| H-05 | Breach notification to the Authority, a minimum 5-year retention of processing records, and appointment of a Chief Data Officer for significant fiduciaries are required. | [Mahbub & Co. analysis](https://mahbub-law.com/key-highlights-of-the-personal-data-protection-ordinance-2025-for-businesses/) |

H-04 conflicts with H-01 on the Ordinance's status. The conservative reading is
that the obligations apply and the text may change. This is a **legal
verification item**, not something this document may settle.

No major hyperscaler region in Bangladesh was identified during research. The
nearest common regions are Singapore and Mumbai. This is a research finding, not
a citation, and must be re-verified before any procurement.

## 2. How our data classifies (proposed)

This mapping is our analysis and requires legal confirmation.

| Data | Proposed category | Consequence |
| --- | --- | --- |
| Station names, schedules, fares | Public/open | Anywhere |
| Aggregated metrics, anonymised analytics | Internal | Transfer permitted with conditions |
| Name, mobile number, email, address | Confidential | Must be stored in Bangladesh |
| Payment references, transaction amounts, refund records | Confidential (financial) | Must be stored in Bangladesh |
| NID or other identity document data (if collected, Q-10) | Confidential | Must be stored in Bangladesh |
| Provider API credentials, secrets | Confidential | Must be stored in Bangladesh |

If this mapping holds, the database, ticket documents and backups cannot sit in
an offshore region. That invalidates the single-region assumption in ADR-A06.

## 3. Options

| Option | Description | Compliance | Latency from Dhaka | Ops burden | Notes |
| --- | --- | --- | --- | --- | --- |
| **O1. In-country colocation / IaaS** | Racks or VMs with a Bangladeshi provider; we run containers, PostgreSQL, backups | Strongest — data never leaves | Lowest (single-digit ms) | High — patching, backups, failover are ours | Requires local capability we have not yet verified |
| **O2. In-country managed platform** | A local provider offering managed PostgreSQL and container hosting | Strong, if it exists | Low | Medium | Availability of managed services is unverified |
| **O3. Offshore hyperscaler region** | Singapore or Mumbai region | Conflicts with H-02 for confidential data | 40–80 ms | Lowest | Fastest to build; highest compliance risk |
| **O4. Hybrid** | Confidential data and all processing in-country; static assets, CDN and redacted telemetry abroad | Compliant if PII never leaves | Low | Medium–high | Two operational surfaces to secure |
| **O5. Offshore with safeguards** | Offshore region plus contractual and encryption controls | Only defensible if data is reclassified internal | 40–80 ms | Lowest | Depends on an unproven classification |

## 4. Recommendation (conditional)

**O4, built on O1 or O2 as the in-country substrate.**

1. Primary PostgreSQL, object storage for tickets, and all application
   processing stay in Bangladesh.
2. Static assets and non-personal content may be served through a global CDN.
3. Telemetry leaves the country only after PII is stripped at the source;
   traces carry identifiers, not personal data.
4. Backups are encrypted, stored in-country, and tested by restore.
5. Offsite disaster recovery is a second in-country site, not another country.

**Why not O3:** it is the easiest option and the most likely to breach H-02.
Latency is also worse than hosting in-country, so the trade-off does not
favour it even before compliance.

**What this costs us:** ADR-A06 now assumes no managed platform until Q-15c is
answered. If O2 is unavailable, we inherit patch management, PostgreSQL
operations, backup verification and failover — a real capacity question for a
small team, and a direct input to Q-17.

## 5. Impact on related documents

| Document | Impact | Applied |
| --- | --- | --- |
| ADR-A06 (deployment) | "Single region" becomes "single country, possibly two sites"; managed platform may become self-managed | Revised 2026-12-01; Accepted 2026-12-02 (provider open, Q-15c) |
| TECH_STACK.md | Hosting section and the ~40–80 ms latency assumption | Revised 2026-12-01 |
| ARCHITECTURE.md §8 | Deployment topology and DR statement | Revised 2026-12-01 |
| NFR-604 | Remains **[U]** until legal confirms the classification | Not changed |
| REQUIREMENTS CON-008 | Remains **[U]** for the same reason | Not changed |

The architecture documents have been brought into line with the residency
requirement. The requirement itself stays `U`: the *design* commits to
in-country storage, the *legal basis* is still unverified (Q-15, Q-11).

## 6. Verification checklist before a decision

1. Obtain a legal opinion on: whether the Ordinance is in force, the operative
   text, and the classification of payment and identity data.
2. Confirm the compliance deadline in writing.
3. Confirm whether confidentiality obligations extend to backups and logs.
4. Verify which Bangladeshi providers offer managed PostgreSQL and container
   hosting, with SLAs.
5. Confirm whether a Chief Data Officer appointment is required at our scale.
6. Re-verify the absence of a hyperscaler region in-country.

## 7. Open questions

| ID | Question |
| --- | --- |
| Q-15 | Which hosting option is approved once legal advice is available? |
| Q-15a | Does the confidentiality obligation extend to logs and backups? |
| Q-15b | Is a Chief Data Officer required for this organisation? |
| Q-15c | Which in-country providers can meet the SLA we need? |

## Sources

- Digital Policy Alert, PDPO 2025 — <https://digitalpolicyalert.org/change/18756-personal-data-protection-ordinance-2025-ordinance-no-61-of-2025>
- bdlaws, Personal Data Protection Ordinance 2025 — <https://bdlaws.minlaw.gov.bd/act-1574.html>
- Mahbub & Co., key highlights for businesses — <https://mahbub-law.com/key-highlights-of-the-personal-data-protection-ordinance-2025-for-businesses/>
- bd-scl, compliance note — <https://bd-scl.com/insights/personal-data-protection-ordinance-2025-compliance.html>
- CCIA, views on the PDPO — <https://ccianet.org/wp-content/uploads/2026/04/CCIA-Views-on-Bangladeshs-Personal-Data-Protection-Ordinance.pdf>
