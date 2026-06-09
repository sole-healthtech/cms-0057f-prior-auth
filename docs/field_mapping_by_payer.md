# Field Mapping by Payer

This document records how each payer's CMS-0057-F disclosure maps to the project's standard schema (`pa_metrics_cy2025.csv`). It also records format-related obstacles encountered during extraction.

Each entry follows this structure:
- **Source URL** and **format**
- **Field mapping table** (payer's label → schema column)
- **Infrastructure obstacles**
- **Unresolvable gaps** (fields that cannot be populated from available data)

---

## UnitedHealthcare

### MA — Medicare Advantage
**URL:** https://www.uhc.com/legal/cms-interoperability-prior-authorization/medicare-advantage  
**PDF (contract-level):** https://www.uhc.com/content/dam/uhcdotcom/en/Legal/PDF/CMS-Interoperability-Medicare-Advantage-2025.pdf  
**Format:** HTML (summary) + PDF (H-contract detail)  
**Status:** HTML extracted; PDF pending download

| Payer label | Schema field | Notes |
|---|---|---|
| "95.4% of prior authorizations are approved" | Approval rate (derive: denial_rate = 1 - approval_rate) | Rounded; raw counts in PDF |
| "24 hrs average time" | avg_days_standard (approx.) | Narrative stat, not a field |
| H-contract PDF table | plan_id, pa_requests_total, pa_denied_total, etc. | Requires PDF download — format TBD on download |

**Exclusions documented by UHC:**
- Prescription drugs (not under the medical benefit)
- Members enrolled in non-integrated entities
- Transitions to post-acute care
- Prior authorization requests submitted to capitated-delegated providers
- Behavioral health delegates, physical health delegates, dental delegates

**Obstacle:** HTML page presents PA rate (% of claims requiring PA) alongside approval rate figures. These are distinct metrics. See IF-002 in infrastructure_findings.csv.

---

### Medicaid
**URL:** https://www.uhc.com/legal/cms-interoperability-prior-authorization/medicaid  
**Format:** HTML  
**Status:** HTML reviewed; denial rate not determinable from HTML

| Payer label | Schema field | Notes |
|---|---|---|
| "1.1% of claims require prior authorization" | NOT denial_rate — this is PA rate | See IF-002 |

**Unresolvable gap:** Denial rate (denials / PA requests) cannot be computed from HTML. Requires separate disclosure document not yet located.

---

### ACA Marketplace
**URL:** https://www.uhc.com/legal/cms-interoperability-prior-authorization/aca-marketplace  
**Format:** HTML  
**Status:** Same limitation as Medicaid page

---

## Additional Payers

Field mappings for Humana, Aetna, Elevance, Molina, Cigna, Kaiser, and Centene will be added as extraction and normalization are completed. Source discovery and extraction status are tracked in payer_manifest.csv.

---

## State Medicaid FFS Programs

### New Jersey
**URL:** https://www.nj.gov/humanservices/dmahs/news/metrics/CY%202025%20FFS%20Prior%20Authorization%20Metrics%20Report.pdf  
**Format:** PDF with tabular data  
**Status:** Metrics confirmed from document snippet; full PDF extraction pending

| Payer label | Schema field | Value |
|---|---|---|
| Total standard requests | pa_requests_total | 889,627 |
| Request approved | pa_approved_initial | 883,132 (99.27%) |
| Request denied | pa_denied_total | 2,388 (0.27%) |
| Approved with extended timeframe | (note only) | 1,266 (0.14%) |
| Approved only after appeal | pa_approved_after_appeal | 0 (0%) |

**Pending from full PDF:** Expedited request metrics, appeal volume denominator.

---

### California Medi-Cal FFS
**URL:** https://www.dhcs.ca.gov/vi/provgovpart/Documents/Interoperability-Prior-Auth-Metrics-Reports/Medi-Cal-2025-Prior-Auth-Metrics.pdf  
**Format:** PDF  
**Status:** Partial data from snippet; full extraction pending

| Payer label | Schema field | Value |
|---|---|---|
| Average calendar days (combined) | avg_days_standard (proxy — combined) | 4 days |
| Median calendar days (combined) | (not in schema) | 2 days |

**Obstacle:** Standard and expedited requests reported combined. See IF-003.

**Pending from full PDF:** Total request volume, approval/denial counts, appeal data.

---

### Utah Medicaid FFS
**URL:** https://medicaid-documents.dhhs.utah.gov/Documents/pdfs/Prior%20Authorization%20Annual%20Metrics%20Report_2025.pdf  
**Format:** PDF  
**Status:** Confirmed accessible; extraction pending

Preliminary note from snippet: "In 2025, the total number of prior authorizations was 50,385." 13,070 requests excluded from timeframe analysis (longer than 14 days without associated extension).

**Potential comparability issue:** 13,070 requests excluded from denominator for timeframe analysis creates a non-standard denominator. Requires documentation in `notes` column.
