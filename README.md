# Credit Risk Exploratory Data Analysis & Underwriting Scorecard

An end-to-end **15-phase Credit Risk Exploratory Data Analysis (EDA)** project evaluating **307,511 current loan applicants** integrated with **1,670,214 historical loan applications**. The analysis identifies key default risk drivers, validates them with parametric and non-parametric hypothesis tests, and translates them into an interpretable **5-flag underwriting risk-tier scorecard**.

---

## Project Overview

Consumer lending institutions face severe financial losses when high-risk borrowers default, yet overly strict underwriting rejects creditworthy customers. This project systematically cleans, engineers, merges, and analyzes applicant demographics, financial ratios, external credit bureau scores, and prior borrowing history to separate low-risk borrowers from high-risk segments.

### Datasets
| Dataset | Rows | Columns | Granularity |
| :--- | :---: | :---: | :--- |
| `credit_risk_applicants.csv` | 307,511 | 122 | 1 row per current loan applicant (`SK_ID_CURR`) |
| `credit_risk_previous_loans.csv` | 1,670,214 | 37 | 1 row per historical loan application (`SK_ID_PREV`) |
| **Final Integrated Dataset (`merged_df`)** | **307,511** | **119** | Lossless left join (`94.65%` matched to prior history) |

- **Target Variable (`TARGET`):** `91.93%` Repaid (`282,686`) vs. `8.07%` Payment Difficulties / Default (`24,825`).

---

## 15-Phase Analytical Workflow

1. **Data Ingestion & Structural Audit:** Verified shapes, memory footprint, dtypes, and primary/foreign key uniqueness (`0` duplicate rows).
2. **Missing-Value Audit:** Classified missingness severity and identified structural vs. informative missingness.
3. **Referential Integrity:** Preserved all `307,511` current applicants and `1,670,214` previous records, flagging matched vs. new-to-bank borrowers.
4. **Data Quality & Sentinel Cleaning:** Replaced `365243` employment/timeline sentinels with `NaN` while preserving `DAYS_EMPLOYED_ANOM` (`55,374` rows: `55,352` Pensioners, `22` Unemployed); cleaned invalid `CODE_GENDER == 'XNA'`, `SELLERPLACE_AREA == -1`, and negative down payments.
5. **Missing-Value Treatment:** Engineered binary indicators for informative missingness (`MISSING_BUREAU_REQ`, `MISSING_PROPERTY_INFO`, `MISSING_EXT_SOURCE_3`), dropped `99.64%`-missing interest rate columns and redundant `_MODE`/`_MEDI` property duplicates, and applied skew-resistant median/mode imputation where appropriate.
6. **Outlier & Anomaly Treatment:** Retained all rows to preserve tail risk; winsorized extreme income (`max = 117,000,000`) at the 99th percentile (`472,500`) for visualization (`AMT_INCOME_CAPPED`).
7. **Feature Engineering:** Converted day-relative columns to positive years (`AGE_YEARS`, `EMPLOYED_YEARS`), built affordability ratios (`CREDIT_INCOME_RATIO`, `ANNUITY_INCOME_RATIO`, `GOODS_CREDIT_RATIO`), and created composite external score (`EXT_SOURCE_MEAN`).
8. **Univariate EDA:** Profiled right-skewed financial distributions, borrower demographics, and historical contract statuses.
9. **Target & Segment Risk Profiling:** Quantified default rates across gender, age, education, family status, occupation, housing, and contract type.
10. **Bivariate Analysis:** Contrasted defaulter vs. non-defaulter distributions and previewed historical contract status risk.
11. **Multivariate Analysis:** Mapped compounding risk heatmaps (`Housing × External Score`, `Occupation × Age`, `Employment × Income`, `Income × Credit`).
12. **Correlation & Association Analysis:** Ranked predictors via Pearson $r$, Spearman $\rho$, and Cramér's $V$, and flagged severe multicollinearity (`AMT_CREDIT` vs. `AMT_GOODS_PRICE`, $\rho = 0.98$).
13. **Previous-Loan Integration:** Aggregated `1.67M` historical records to applicant-level behavioral features (`PREV_REFUSED_COUNT`, `PREV_APPROVAL_RATE`, `PREV_REFUSAL_RATE`, `PREV_APP_COUNT`).
14. **Statistical Hypothesis Testing:** Validated risk drivers using Chi-Square, Welch's t-test, Mann-Whitney U, two-proportion z-tests, Cohen's $d$, and rank-biserial correlation.
15. **Underwriting Risk Scorecard & Recommendations:** Built a 4-tier rule-based risk framework and strategic lending playbook.

---

## Key Findings

- **External Credit Scores Dominate:** `EXT_SOURCE_MEAN` is the single strongest predictor of default (**Cohen's $d = -0.8361$**, **rank-biserial $r = 0.4329$**, **Cramér's $V = 0.2058$**). Combining very low external scores (`Q1`) with **Rented apartment** housing pushes default rates to **20.01%**, compared to **2.62%** for top-quartile (`Q4`) borrowers in owned houses/apartments.
- **Prior Refusals Escalate Risk Monotonically:** Default rates climb steadily from **5.96%** (No History) and **7.07%** (0 Refusals) to **8.83%** (1 Refusal), **10.65%** (2–3 Refusals), and **13.34%** (4+ Refusals).
- **Employment Stability Outweighs Raw Income:** High-income (`Q4`) applicants with under 3 years of tenure default at **9.03%–9.68%**, worse than low-income (`Q1`) applicants with 10+ years of tenure (**5.84%**). Raw `INCOME_GROUP` ranks weakest among categorical predictors ($V = 0.0236$).
- **Informative Missingness Matters:** Applicants missing credit bureau inquiry records default at **10.34%** vs. **7.72%** when present (**+2.62 pp**, $z = 18.21$, $p < 0.001$).

---

## 5-Flag Underwriting Risk Scorecard

Combining the five statistically validated risk flags—**Very Low External Score (`Q1`)**, **2+ Prior Refusals**, **Age < 30**, **Employment < 3 Years**, and **Missing Bureau Inquiries**—segments the portfolio into four clear risk tiers:

| Underwriting Risk Tier | Applicants | Portfolio Share | Default Rate | Risk Lift vs. Avg | % of All Defaults |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Tier 1: Low (0 flags)** | 119,260 | 38.78% | **3.85%** | 0.48× | 18.51% |
| **Tier 2: Moderate (1 flag)** | 104,997 | 34.14% | **7.69%** | 0.95× | 32.53% |
| **Tier 3: High (2 flags)** | 54,434 | 17.70% | **12.79%** | 1.58× | 28.04% |
| **Tier 4: Critical (3+ flags)** | 28,820 | 9.37% | **18.02%** | **2.23×** | 20.91% |

> **Impact:** **Tier 4** defaults at **4.68×** the rate of **Tier 1**. Together, **Tiers 3 & 4** represent only **27.07%** of applicants yet capture **48.95%** of all portfolio defaults.

---

## Strategic Lending Recommendations

1. **Prioritize Low-Risk Segments:** Expand approvals for **Office Apartment (6.57%)** and **House / Apartment (7.80%)** residents, **Revolving loans (5.48%)**, **Female applicants (7.00%)**, **Higher Education graduates (5.36%)**, and skilled professionals with **5+ years of tenure**.
2. **Implement Tiered Decisioning:** Fast-track **Tier 1** for straight-through approval, apply standard checks to **Tier 2**, require employment/income verification and tighter loan-to-goods caps for **Tier 3**, and route **Tier 4** to senior review, collateral/co-signer requirements, or automated decline.
3. **Enforce Refusal-Velocity & Thin-File Guardrails:** Apply cooling-off periods for applicants with **2+ prior refusals** or **11+ past applications (9.93% default)**, and cap initial limits for thin-file applicants with `MISSING_BUREAU_REQ = 1`.

---

## Tech Stack & Repository Structure

- **Tools:** Python 3, Pandas, NumPy, Matplotlib, Seaborn, SciPy (`scipy.stats`)
- **Files:**
  - `main.ipynb` — Full 15-phase EDA, visualizations, hypothesis tests, and risk scorecard
  - `credit_risk_eda_report.pdf` — Executive summary & underwriting report
  - `README.md` — Project documentation

---

## How to Run

1. Clone the repository and place `credit_risk_applicants.csv` and `credit_risk_previous_loans.csv` in the project root directory.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy jupyter
   ```
3. Open `main.ipynb` in Jupyter Notebook or VS Code and select **Restart Kernel & Run All Cells**.
