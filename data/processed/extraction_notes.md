# Extraction Notes

Running log of field mapping decisions, metric definition ambiguities, and methodology notes.

These notes document extraction and normalization decisions made during dataset construction. They are intended to provide provenance for transformations applied to source data and to support reproducibility of the final dataset.

Format: `[DATE] [PAYER] [FIELD]: [DECISION]`

---

## 2026-06-07 — UnitedHealthcare, all markets

**Decision:** The UHC HTML disclosure pages present "X% of claims require prior authorization" as the lead metric. This is the **PA rate** (prior auth requests / total claims submitted), not the **denial rate** (denied requests / total PA requests) as required by CMS-0057-F.

These are different metrics:
- PA rate denominator = all claims
- Denial rate denominator = PA requests only

A reader comparing UHC's HTML to a payer reporting denial rate would be comparing metrics with different denominator bases. This is documented as Infrastructure Finding IF-002.

**Action:** denial_rate for all UHC HTML-only rows set to NULL until raw counts from PDF are extracted. Row notes flag the distinction.

---

## 2026-06-07 — UnitedHealthcare, all markets (exclusion scope)

**Decision:** UHC's footnotes exclude the following from all metrics:
1. Prescription drugs (not under medical benefit)
2. Members in non-integrated entities
3. Transitions to post-acute care
4. Capitated-delegated providers
5. Behavioral health, physical health, and dental delegates

These exclusions are standard CMS guidance for MA reporting, but their scope affects comparability with plans that include some of these categories or use different delegate structures. Exclusions documented in `notes` column.

---

## 2026-06-07 — California Medi-Cal FFS, turnaround metrics

**Decision:** California combined standard and expedited requests into a single turnaround metric ("4 days average, 2 days median"). CMS-0057-F requires separate reporting for standard (7-day threshold) and expedited (72-hour threshold) requests.

`standard_within_timeframe_pct` and `expedited_within_timeframe_pct` set to NULL for CA FFS. `avg_days_standard` populated with the combined average (4 days) with caveat noted. This makes CA FFS incomparable on turnaround metrics to payers with disaggregated reporting.

Classified as Infrastructure Finding IF-003.

---

## 2026-06-07 — Appeal success metric: denominator definition

CMS disclosures generally permit calculation of:

**Appeal Success Rate = Appeals Overturned / Appeals Filed**

This project uses that definition for `appeal_overturn_rate`.

A separate derived metric may be calculated where data permit:

**Net Denial Reversal Rate = Appeals Overturned / Total Denials**

These metrics answer different questions:
- Appeal Success Rate measures the outcome of the appeals process once initiated.
- Net Denial Reversal Rate estimates the proportion of all initial denials ultimately reversed.

Both may be analytically useful but should not be interpreted interchangeably.

---

## General Design Notes & Schema Enhancements

### Candidate Schema Enhancement — v2 Manifest (Do Not Implement Until Collection Sprint Complete)

After initial payer cohort is fully collected, consider adding four accessibility 
friction metrics to payer_manifest.csv:

| Column | Type | Definition |
|---|---|---|
| searchability_index | Binary (0/1) | Does searching the regulatory ID (CMS-0057-F) on the payer's site return the disclosure on page 1? |
| extraction_feasibility | Ordinal (0-2) | 0=standard HTML fetch works; 1=requires JS rendering; 2=requires login or CAPTCHA |
| terminology_alignment | Binary (0/1) | Does the disclosure page include the term "CMS-0057-F"? |
| path_depth | Integer | Number of clicks from payer homepage to reach the data |

These four fields operationalize observed accessibility characteristics into reproducible, comparable metrics across payers. Implement as a single retroactive scoring 
pass after all payers are processed.

Preliminary scoring deferred until cohort collection is complete.