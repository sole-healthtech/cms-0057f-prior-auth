# CMS-0057-F Prior Authorization Transparency: A Clinical AI Infrastructure Analysis

**Author:** Sole Erwin, RN, BSN  
**GitHub Org:** [sole-healthtech](https://github.com/sole-healthtech)  
**Report Year:** CY 2025 (first mandatory disclosure year)  
**Status:** v0.1 — Initial payer cohort complete: 10 payers, 9 of them with extracted metrics (64 rows), and 14 infrastructure findings. `payer_manifest.csv` tracks 11 payers; see [Payer Counts](#payer-counts). EDA and additional payers in progress.

> **Notice:** This repository utilizes entirely public regulatory disclosure data published by payers in compliance with CMS-0057-F (CMS Interoperability and Prior Authorization Final Rule). All analyses are based strictly on primary-source public records accessed March–June 2026. This project is intended for educational and clinical AI governance benchmarking purposes only. The data, findings, and methodology contained herein are not intended for use in clinical decision-making, patient care, or production-level healthcare environments and have not been validated for safety, compliance, or regulatory requirements. For inquiries regarding clinical AI governance, data validation, or consulting engagements, contact: sole.clinicalai@outlook.com

---

## What This Project Is

Under the CMS Interoperability and Prior Authorization Final Rule (CMS-0057-F), impacted payers were required to publicly post prior authorization metrics for calendar year 2025 by March 31, 2026. It was the first time in U.S. healthcare history that denial rates, appeal outcomes, and decision turnaround times were required to be disclosed publicly.

This project does not scrape or reproduce a third-party aggregator's database. It builds a standardized, reproducible dataset from primary sources — the actual disclosures payers posted on their own websites — and documents the process of doing so.

The central research question is not "who denies more."

It is: **How difficult is it to construct a standardized, machine-readable dataset from decentralized CMS-0057-F disclosures — and what does that difficulty tell us about the state of clinical AI infrastructure?**

If the underlying data infrastructure is fragmented, inconsistently defined, and not consistently machine-readable — then the AI systems built on top of it inherit those failure modes.

---

## Why That Question Matters for Clinical AI

Health plans and health systems are actively deploying AI tools to support and automate portions of prior authorization workflows. Those tools are trained on, and evaluated against, data. This project surfaces infrastructure failures at the data layer before any model is trained.

---

## What the Rule Actually Required

CMS-0057-F required impacted payers (Medicare Advantage organizations, Medicaid managed care plans, CHIP managed care entities, state Medicaid/CHIP FFS programs, and QHP issuers on FFEs) to report the following metrics annually, covering the prior calendar year:

| Metric | Description |
|---|---|
| `pa_requests_total` | Total prior authorization requests submitted |
| `pa_approved_total` | Total approved (including initial + after appeal) |
| `pa_denied_total` | Total denied |
| `denial_rate` | Denials as % of total requests |
| `pa_approved_after_appeal` | Approvals that required appeal to obtain |
| `appeal_overturn_rate` | Overturned appeals as % of total appeals filed |
| `standard_within_timeframe` | % of standard (7-day) decisions made on time |
| `expedited_within_timeframe` | % of expedited (72-hour) decisions made on time |
| `avg_decision_days_standard` | Average calendar days for standard decisions |
| `avg_decision_days_expedited` | Average calendar days for expedited decisions |

**Reporting granularity varies by plan type:**
- MA organizations report at the **H-contract level**
- State Medicaid/CHIP FFS programs report at the **state level**
- Medicaid managed care plans and CHIP entities report at the **plan level**
- QHP issuers on FFEs report at the **issuer level**

**Notable regulatory rollback:** In June 2025, the Trump administration announced it would not enforce the CY 2025 requirement for health equity analyses — the provision that would have broken out denial and approval rates by vulnerable population subgroups (dually eligible individuals, low-income enrollees, individuals with disabilities). The data gap this creates is a significant clinical AI governance concern and is documented in this project.

---

## Data Sources

This project collects data **directly from payer-published CMS-0057-F disclosures**. No third-party aggregator data is used.

**Payer cohort (curated sample of major U.S. health plans):**

| Payer | Market Segments | Disclosure Format | Source URL |
|---|---|---|---|
| UnitedHealthcare | MA, Medicaid, ACA, Employer | HTML summary + PDF | https://www.uhc.com/legal/cms-interoperability-prior-authorization |
| Aetna (CVS Health) | MA | PDF (84 pages, percentages only) | https://www.aetna.com/content/dam/aetna/pdfs/wwwaetnamedicarecomSSL/individual/website/2025_PA_Metric_Report.pdf |
| Humana | MA (32 contracts), Medicaid (9 states) | PDF (41 separate files) | https://provider.humana.com/coverage-claims/prior-authorizations/prior-authorization-metrics |
| Elevance Health (Anthem) | Medicaid (Indiana) | PDF embedded in utilization report | https://www.anthem.com/in/medicaid/referrals-preapprovals-prior-authorizations |
| Centene | Medicaid, MA, ACA | Fragmented across subsidiary domains (WellCare, Health Net, Ambetter) | centene.com — no disclosure |
| Cigna Healthcare | ACA (Tennessee) | PDF (1,122-page procedure-level detail) | https://www.cigna.com/static/www-cigna-com/docs/tennessee-annual-prior-authorization-statistics-2025.pdf |
| Kaiser Permanente | MA + Medicaid (9 regions) | PDF + XML per region | https://healthy.kaiserpermanente.org/legal-regulatory/reports/cms-prior-authorization |
| Molina Healthcare | Medicaid (Nebraska CHIP) | Inline HTML table on provider page | https://www.molinahealthcare.com/providers/ne/medicaid/Claims/priorauth.aspx |
| New Jersey Medicaid FFS | Medicaid FFS | PDF | https://www.nj.gov/humanservices/dmahs/news/metrics/CY%202025%20FFS%20Prior%20Authorization%20Metrics%20Report.pdf |
| California Medi-Cal FFS | Medicaid FFS | PDF | https://www.dhcs.ca.gov/vi/provgovpart/Documents/Interoperability-Prior-Auth-Metrics-Reports/Medi-Cal-2025-Prior-Auth-Metrics.pdf |

Data were collected directly from payer-published reports. Each row in the dataset includes a `source_url` field linking to the original disclosure document.

### Payer Counts

Three payer counts appear in this repository. All three count at the same level, a parent organization or a state FFS program (not a plan or contract); they differ only in which payers they include.

| Count | Where | What it counts |
|---|---|---|
| 11 | `payer_manifest.csv`, distinct `payer` values | Every payer tracked for source discovery, whatever its status: 8 parent organizations and 3 state Medicaid FFS programs (New Jersey, California, Utah). |
| 10 | Payer cohort table above | The 11 tracked payers except Utah Medicaid FFS, whose disclosure has been located but not yet extracted. |
| 9 | `pa_metrics_cy2025.csv`, distinct `payer` values | Payers with at least one row in the dataset: the 10 cohort payers except Centene, whose manifest rows are still `pending_location` (no disclosure URL recorded). Centene publishes no CMS-0057-F disclosure at centene.com, and its subsidiary brands' disclosures have not been collected yet (IF-012). |

Rows are not payers: the manifest's 22 rows are payer × market pairs, and the 64 rows of `pa_metrics_cy2025.csv` are reporting units such as MA contracts, state plans, and national aggregates.

Payer names are not identical across files. `Elevance Health` in the manifest is `Elevance Health (Anthem)` in the metrics file, and `California DHCS Medi-Cal FFS` in both CSVs is "California Medi-Cal FFS" in the table above. Match payers by organization, not by exact name, when checking these counts.

---

## Repository Structure

```
cms-0057f-prior-auth/
│
├── README.md                          ← This file
│
├── data/
│   ├── raw/                           ← Original disclosure PDFs (preserved as-is)
│   │   └── [payer_name]/
│   │       └── [plan_id]_cy2025.pdf
│   │
│   └── processed/
│       ├── payer_manifest.csv         ← Disclosure source tracking
│       ├── pa_metrics_cy2025.csv      ← Standardized dataset
│       └── extraction_notes.md        ← Field mapping decisions, caveats, ambiguities
│
├── notebooks/
│   ├── 01_extract_metrics.ipynb       ← Data collection and standardization workflow
│   ├── 02_eda.ipynb                   ← Exploratory data analysis
│   └── 03_infrastructure_findings.ipynb ← Clinical AI infrastructure analysis
│
└── docs/
    ├── data_dictionary.md             ← Field definitions and CMS regulatory citations
    └── field_mapping_by_payer.md      ← How each payer's disclosure maps to schema
```

---

## Data Schema

**`pa_metrics_cy2025.csv`**

| Column | Type | Description |
|---|---|---|
| `payer` | string | Parent organization name |
| `plan_name` | string | Plan or contract name as reported |
| `plan_id` | string | CMS contract or plan ID (e.g., H-number for MA) |
| `state` | string | State abbreviation (2-letter) |
| `market` | string | `MA`, `Medicaid_MCO`, `Medicaid_FFS`, `CHIP_MCO`, `CHIP_FFS`, `ACA_QHP` |
| `report_level` | string | `contract`, `plan`, `state`, `issuer` |
| `denominator_basis` | string | Definition used for the reported rate (e.g., total PA requests, total claims) |
| `source_document` | string | Specific filename from which the metric was extracted |
| `pa_requests_total` | integer | Total PA requests in CY 2025 |
| `pa_approved_initial` | integer | Approved on initial review |
| `pa_denied_total` | integer | Total denied |
| `denial_rate` | float | `pa_denied_total / pa_requests_total` |
| `pa_appealed` | integer | Total appeals filed |
| `pa_approved_after_appeal` | integer | Denials overturned on appeal |
| `appeal_overturn_rate` | float | `pa_approved_after_appeal / pa_appealed` |
| `standard_within_timeframe_pct` | float | % standard decisions within 7 calendar days |
| `expedited_within_timeframe_pct` | float | % expedited decisions within 72 hours |
| `avg_days_standard` | float | Average calendar days, standard decisions |
| `avg_days_expedited` | float | Average calendar days, expedited decisions |
| `report_year` | integer | `2025` |
| `extraction_date` | date | Date data was extracted from source |
| `source_url` | string | Direct URL to payer's CMS-0057-F disclosure |
| `disclosure_format` | string | `PDF`, `HTML`, `HTML_table`, `PDF_embedded_table` |
| `extraction_method` | string | `manual`, `pdf_parse`, `html_scrape` |
| `notes` | string | Field definition ambiguities, exclusions, caveats |

---

## Key Definitions to Watch

The CMS rule defines these metrics, but payer disclosures reveal significant interpretive variation. The `notes` column and `field_mapping_by_payer.md` document where payers diverge. Known ambiguities:

- **Exclusion scope**: Most payers exclude drugs, delegated/capitated providers, and behavioral health delegates. Scope varies.
- **Appeal definition**: Some payers count only formal appeals; some include reconsideration requests.
- **Denominator for denial rate**: Some use total requests; some use total adjudicated requests (excluding withdrawals and pend-to-close).
- **Expedited vs. standard split**: Some payers report combined; some report separately.

---

## Infrastructure Findings (Preliminary)

| ID | Category | Payer | Summary |
|---|---|---|---|
| IF-001 | Disclosure format | UnitedHealthcare | HTML pages present percentages only; raw counts require separate PDF download |
| IF-002 | Metric definition divergence | UnitedHealthcare | PA rate presented instead of CMS-required denial rate |
| IF-003 | Schema incompatibility | California Medi-Cal FFS | Standard and expedited requests reported combined |
| IF-004 | Health equity data gap | All MA payers | Population-level stratification data not available in CY 2025 disclosures |
| IF-005 | Source discoverability | Aetna | 84-page PDF buried in legacy subdirectory, not linked from navigation |
| IF-006 | Source discoverability | Humana | Term "CMS-0057-F" absent from humana.com; disclosure on provider portal only |
| IF-007 | Client-side rendering | Humana | Disclosure page requires JavaScript; standard HTML fetch returns empty page |
| IF-008 | Reporting unit heterogeneity | Humana | 41 separate PDFs; no aggregate summary |
| IF-009 | Disclosure context embedding | Elevance/Anthem | CMS-0057-F metrics embedded inside 47-page general utilization report |
| IF-010 | Metric presentation inversion | Elevance/Anthem | Reports "appeal denial rate" (inverse of all other payers) |
| IF-011 | Source discoverability | Elevance/Anthem | No centralized disclosure page; metrics buried in state Medicaid member pages |
| IF-012 | Parent organization absence | Centene | No disclosure at centene.com; fragmented across subsidiary brand domains |
| IF-013 | Reporting granularity inversion | Cigna | 1,122-page procedure-level detail; no aggregate summary row |
| IF-014 | Contract ID reuse across regions | Kaiser Permanente | Same H-contract ID reports materially different metrics across regions |

---

## Manifest Status Definitions

`payer_manifest.csv` functions as the project control table, tracking 
discovery and extraction progress for each payer disclosure.

- `pending_location` — A payer is expected to publish a CMS-0057-F 
  disclosure, but a disclosure URL has not yet been located.
- `confirmed` — The disclosure has been located and manually verified.
- `extracted` — The disclosure has been reviewed and relevant metrics 
  have been incorporated into the standardized extraction workflow. 
  Implies confirmed.

The manifest records not only where disclosures are located, but also 
the format and structure in which they are presented, allowing the 
extraction process itself to be analyzed as part of the project.

---

## How to Reproduce This Dataset

1. See `data/processed/payer_manifest.csv` for the current payer list and source URLs
2. Download or access the disclosure at each `source_url`
3. Map fields using `docs/field_mapping_by_payer.md`
4. Follow extraction workflow in `notebooks/01_extract_metrics.ipynb`
5. All field mapping decisions and caveats are documented in `data/processed/extraction_notes.md`

Every observation in `pa_metrics_cy2025.csv` is directly auditable via its `source_url`.

---

## Citation

If you use this dataset or methodology:

> Erwin, S. (2026). *CMS-0057-F Prior Authorization Transparency: A Clinical AI Infrastructure Analysis* [Data set and methodology]. GitHub. https://github.com/sole-healthtech/cms-0057f-prior-auth

---

## License

Data extracted from public CMS-0057-F disclosures. Methodology and original analytical work © 2026 Sole Erwin. See LICENSE for terms.
