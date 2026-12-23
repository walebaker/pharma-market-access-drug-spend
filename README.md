# Pharmaceutical Market Access & Pricing Power Analysis (CMS Medicare Part D, 2024)

## Executive Summary
Understanding how patent exclusivity, generic competition, and specialty therapeutic positioning shape payer expenditure is core to pharmaceutical **Market Access** and **Health Economics & Outcomes Research (HEOR)**. Using live longitudinal expenditure data from the **Centers for Medicare & Medicaid Services (CMS) Open Data API** (2024 release), this project leverages **Python** and **SQL** to quantify prescription drug spending concentration, per-claim pricing power, and unit-price compound annual growth rates (CAGR) across single-source branded therapies and multi-source generic markets.

![CMS Medicare Part D Market Access Summary](medicare_market_access_summary.png)

---

## Key Market Access & Commercial Findings
1. **14.8x Per-Claim Pricing Premium for Single-Source Therapies:**
   * Across 480 analyzed overall drug formulations, **single-source products** ($n = 313$, sole manufacturer) generated **$24.31 billion** in total annual spend at an average of **$7,447.59 per claim**, compared to **$6.65 billion** and **$504.25 per claim** for **multi-source products** ($n = 167$, $\ge 2$ manufacturers).
2. **Loss of Exclusivity (LOE) Drives Rapid Unit-Price Deflation:**
   * Multi-source therapies experienced an average unit-price contraction of **-5.64% CAGR**, whereas single-source therapies maintained positive pricing resilience (**+0.23% CAGR**). High-volume genericized staples such as **Atorvastatin Calcium** (30 manufacturers) compressed to **$10 per claim** across $756.5M in total spend.
3. **Specialty Oncology & Antiviral Revenue Concentration:**
   * Top expenditure was led by **Biktarvy** ($3,456.1M; $4,111/claim), **Brukinsa** ($1,724.4M; $13,187/claim), **Calquence** ($1,702.0M; $13,910/claim), and **Cabometyx** ($1,216.7M; $24,222/claim), illustrating how targeted specialty therapies sustain high per-claim reimbursement relative to primary-care respiratory inhalers (**Breo Ellipta**, $520/claim).

---

## Technical Architecture & Methods
* **API Data Ingestion (`Python`, `requests`, `pandas`):** Queried the live CMS Medicare Part D Spending by Drug REST API, dynamically parsed multi-year expenditure and CAGR columns, and filtered `Mftr_Name = 'Overall'` records to prevent manufacturer-level double counting.
* **Relational Market Segmentation (`SQLite`, `SQL`):** Engineered SQL `CASE WHEN` market exclusivity segments and aggregate KPIs (`SUM`, `AVG`, `COUNT`) to benchmark spend concentration and unit-price trajectories.
* **Executive Visualization (`matplotlib`):** Produced a dual-panel commercial summary comparing top-10 product spend and exclusivity-driven claim reimbursement.

---

## Repository Structure
* `01_medicare_part_d_pricing_analysis.ipynb` — End-to-end Jupyter Notebook containing CMS API ingestion, SQLite market segmentation queries, and executive visualizations.
* `medicare_market_access_summary.png` — Exported 2024 Medicare Part D spending and exclusivity pricing chart.

---

### Author
**Taiwo Adewale David** — MSc Protein Science | MBA Health Business Management | Data Analytics & Bioinformatics (University of Oulu)  
[Connect on LinkedIn](https://linkedin.com)


