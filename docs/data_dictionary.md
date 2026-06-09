# Data Dictionary: pa_metrics_cy2025.csv

> **Notice:** This repository utilizes entirely public regulatory disclosure data published by payers in compliance with CMS-0057-F (CMS Interoperability and Prior Authorization Final Rule). All analyses are based strictly on primary-source public records accessed March–June 2026. This project is intended for educational and clinical AI governance benchmarking purposes only. The data, findings, and methodology contained herein are not intended for use in clinical decision-making, patient care, or production-level healthcare environments and have not been validated for safety, compliance, or regulatory requirements. For inquiries regarding clinical AI governance, data validation, or consulting engagements, contact: sole.clinicalai@outlook.com

**Regulatory basis:** CMS-0057-F (89 FR 8758, February 8, 2024)  
**Reporting regulation:** 42 CFR §422.119 (MA), §438.210 (Medicaid MCO), §440.230(e)(3) (Medicaid FFS/CHIP FFS), §156.122 (QHP)  
**First required disclosure:** March 31, 2026 (covering CY 2025)

---

## Fields

### Identification

**`payer`**  
Parent organization name (e.g., "UnitedHealthcare", "Aetna (CVS Health)").  
Use the legal entity name, not the plan brand name.

**`plan_name`**  
Plan or contract name as it appears in the disclosure document.

**`plan_id`**  
CMS contract or plan identifier.  
- MA: H-number (e.g., H0001)  
- Medicaid MCO: plan contract ID assigned by state  
- QHP: issuer ID on FFE  
- State FFS: state abbreviation  

**`state`**  
Two-letter state abbreviation. For multi-state contracts, use the primary filing state or replicate the row per state if data is disaggregated.

**`market`**  
One of: `MA`, `Medicaid_MCO`, `Medicaid_FFS`, `CHIP_MCO`, `CHIP_FFS`, `ACA_QHP`

**`report_level`**  
Granularity of reported data:  
- `contract` — MA H-contract level (required for MA)  
- `plan` — Medicaid MCO plan level  
- `state` — State-level FFS reporting  
- `issuer` — QHP issuer level on FFE  

---

### Volume Metrics

**`pa_requests_total`**  
Total prior authorization requests received and adjudicated during CY 2025.  
*Regulatory basis: 89 FR 8897; metric includes all requests regardless of outcome.*  
*Common exclusions: drugs, non-integrated entities, capitated delegates. Document in `notes`.*

**`pa_approved_initial`**  
Requests approved on initial review (before any appeal).  
*Note: Some payers do not disaggregate initial vs. post-appeal approvals. Mark as NULL if unavailable; document in `notes`.*

**`pa_denied_total`**  
Total requests denied. Includes denials that were later overturned on appeal.

**`denial_rate`**  
Calculated: `pa_denied_total / pa_requests_total`  
*Do not use payer-reported denial rates if definition of denominator is unclear. Calculate from raw counts where available.*

---

### Appeal Metrics

**`pa_appealed`**  
Total appeals filed against denied decisions.  
*Note: Some payers distinguish formal appeals from reconsiderations or peer-to-peer reviews. Document which are included in `notes`.*

**`pa_approved_after_appeal`**  
Denials subsequently overturned through the appeal process.

**`appeal_overturn_rate`**  
Calculated: `pa_approved_after_appeal / pa_appealed`  
*Interpretation note: A high appeal overturn rate paired with a high denial rate may indicate substantial divergence between initial authorization decisions and appeal outcomes. Further investigation is required to determine the underlying causes.*

---

### Turnaround Time Metrics

**`standard_within_timeframe_pct`**  
Percentage of standard (non-urgent) prior authorization decisions made within 7 calendar days.  
*CMS requirement effective January 1, 2026. CY 2025 data reflects pre-compliance performance baseline.*  
*Regulatory basis: 42 CFR §422.568(b) (MA), §438.210(d) (Medicaid MCO)*

**`expedited_within_timeframe_pct`**  
Percentage of expedited (urgent) prior authorization decisions made within 72 hours.

**`avg_days_standard`**  
Average calendar days from submission to decision for standard requests.

**`avg_days_expedited`**  
Average calendar days from submission to decision for expedited requests.

---

### Provenance Fields

**`report_year`**  
`2025` for all records in this dataset. Will increment with future annual disclosures.

**`extraction_date`**  
ISO 8601 date (YYYY-MM-DD) on which data was extracted from the source document.

**`source_url`**  
Direct URL to the payer's publicly posted CMS-0057-F disclosure document.  
*This field makes every data point directly auditable. Every row must have a source_url.*

**`disclosure_format`**  
Documents the original publication format.

Common values include:
- PDF
- HTML

Additional disclosure structure categories are tracked in payer_manifest.csv using the structure_type field (e.g., structured_table, summary_statistics, html_pdf_split, embedded_utilization_report).

**`extraction_method`**  
One of: `manual`, `pdf_parse_tabula`, `pdf_parse_pdfplumber`, `html_parse_beautifulsoup`, `html_manual`

**`notes`**  
Free text. Document field-level caveats, payer-specific exclusions, ambiguous definitions, and any values that could not be confirmed from the source document.

---

## Calculated Fields (computed in notebooks, not stored in CSV)

**`high_denial_flag`**  
Boolean. `True` if `denial_rate > median denial_rate` within the same `market` type.  
Used in EDA for binary comparisons.

**`rubber_stamp_flag`**  
Boolean. `True` if `denial_rate > 0.15` AND `appeal_overturn_rate > 0.50`.  
Indicates a pattern of high initial denial rates combined with frequent reversal on appeal.

**`turnaround_compliance_composite`**  
Average of `standard_within_timeframe_pct` and `expedited_within_timeframe_pct`.

---

## Known Definition Ambiguities (CMS-Acknowledged)

CMS FAQ on 42 CFR prior authorization metrics reporting addresses several ambiguities:

1. **Appeal counting**: The total number of approved PA requests should include both initially approved requests and requests approved after appeal. Some payers add these; others report them as separate line items. Check the denominator.

2. **Withdrawal exclusions**: CMS guidance indicates that withdrawn requests should generally not count in the denominator for denial rate. Not all payers are consistent on this.

3. **Delegated provider exclusions**: MA plans commonly exclude capitated-delegated providers, behavioral health delegates, physical therapy delegates, and dental delegates from MA-level reporting. This can materially affect the reported denominator. Always check footnotes.

4. **Drug exclusions**: All plan types exclude drugs (pharmacy benefit) from these metrics. Medical benefit drugs may be included by some payers; clarify in `notes`.
