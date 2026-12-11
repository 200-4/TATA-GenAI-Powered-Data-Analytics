# GenAI-Powered Data Analytics: Customer Delinquency

![Project preview](https://github.com/your-username/your-repository/raw/main/assets/project-preview.png)

> Replace the image URL above with the GitHub URL for a screenshot or project image you add to `assets/`.

## Project overview

This project uses exploratory data analysis to examine customer account information and delinquency, then translates the findings into practical recommendations for a fair, human-supervised AI collections strategy. The work covers data quality, missing-value treatment, risk-indicator analysis, business recommendations, workflow design, fairness, monitoring, and customer-centered collections actions.

The dataset contains 500 customer records, of which 80 are labeled delinquent (16%). The results are exploratory and do not establish causality or provide a validated prediction model.

## Business problem

Collections teams need to identify accounts that may need timely assistance, prioritize limited agent capacity, and choose an appropriate next action. The goal was to explore which available account attributes might help with this work and to describe how AI could support collections while preserving customer fairness, transparency, and human decision-making for consequential cases.

## Process

1. **Inspect the data:** Reviewed customer-level fields, target balance, missingness, duplicates, category consistency, and numeric ranges.
2. **Prepare the analysis data:** Created a companion cleaned CSV. Missing income values were filled using seeded normal draws constrained to the observed income range and marked with `Income_Imputed`; missing loan balances and credit scores were median-imputed. The report recommends retaining missingness flags and using train-fold-only or multiple imputation for production modeling.
3. **Explore associations:** Compared candidate numeric and payment-history fields against `Delinquent_Account`, including group rates and averages. Treated these as screening results, not proof of predictive performance.
4. **Translate findings into business actions:** Drafted a testable high-utilization outreach pilot, a risk-tiered collections workflow, example rules and actions, and operational/customer outcome KPIs.
5. **Address responsible use:** Identified proxy discrimination and unequal error rates as fairness risks; proposed human review, explanation, data controls, group monitoring, audit trails, and controlled model updates.

## Key findings

- The dataset includes **500 unique customers** and **80 delinquent accounts** (a **16%** positive rate).
- **Income** has 39 missing values (7.8%), **loan balance** has 29 (5.8%), and **credit score** has 2 (0.4%). Employment labels include inconsistent variants that should be standardized only after confirming they represent the same category.
- Four credit-utilization values exceed 1.0; these require checking against the source definition before changing or removing them.
- The highest absolute point-biserial correlations reported for numeric features were extremely small: income (+0.045), account tenure (-0.040), and credit score (+0.035). Commonly expected indicators—including missed-payment count, utilization, debt-to-income ratio, and loan balance—also showed weak or inconsistent separation.
- Threshold and monthly-payment-status patterns were not stable enough to support confident individual risk ranking. Validate label construction, observation timing, and possible leakage before modeling.
- Therefore, the project recommends treating missed/late payments, utilization, debt burden, and credit score as **candidate signals to validate**, not as established predictors or automatic decision rules.

## Business recommendations explored

- Pilot supportive, targeted outreach for accounts above a defined utilization threshold, measuring delinquency outcomes against a baseline and comparison group before scaling.
- Use AI to organize account review and suggest approved next steps, while keeping people involved in disputes, hardship requests, uncertain cases, and consequential escalations.
- Track cure and roll rates alongside complaints, contact burden, support access, fairness gaps, and customer outcomes.

## Tools and technologies

- **Microsoft Excel** — source workbook and data review.
- **CSV** — cleaned analysis dataset.
- **Python** — reproducible summary calculations and seeded income imputation, as documented in the analysis report.
- **Generative AI** — assisted with structuring the analysis and drafting recommendations; reported numeric findings were calculated from the data.
- **Git / GitHub** — version control and project sharing (initialize or connect this folder to your GitHub repository when ready).

## Skills demonstrated

- Exploratory data analysis (EDA) and data profiling
- Data quality review: missingness, duplicates, inconsistent categories, and outlier checks
- Data cleaning and missing-value imputation, including reproducible seeded imputation and imputation flags
- Descriptive statistics and association analysis for a binary outcome
- Delinquency risk-indicator interpretation and limits of small, imbalanced datasets
- Business problem framing and translation of analysis into recommendations
- SMART goal setting and pilot measurement design
- AI-assisted collections workflow and risk-tier action design
- Human-in-the-loop decision design and explainability
- Fairness risk identification, proxy-feature review, and subgroup monitoring
- KPI selection, audit planning, and model monitoring
- Responsible GenAI use and clear stakeholder communication

## Repository contents

| File | Description |
|---|---|
| `Delinquency_prediction_dataset.xlsx` | Source workbook used for the analysis |
| `Delinquency_prediction_cleaned.csv` | Companion cleaned dataset with an `Income_Imputed` indicator |
| `EDA_SummaryReport.md` | Detailed EDA findings, data-quality notes, and imputation recommendations |
| `EDA_Summary Report.docx` | Formatted EDA report |
| `Example_Business_Summary_Report.docx` | Business summary deliverable |
| `Presentation_Answer.pptx` | Project presentation |
| `agent.md` | Project task brief and analysis prompts |

## Limitations and next steps

This is a small exploratory dataset with 80 positive examples and weak or surprising univariate relationships. Before operational use, confirm source definitions and target timing, review any fields that may overlap the outcome period, standardize verified categories, and evaluate a leakage-safe model with temporal validation, calibration, precision-recall measures, subgroup checks, and human review. The current project does not contain a validated production model.

## Image

Add a preview image or dashboard screenshot in `assets/`, then replace the placeholder image URL at the top with its GitHub URL, for example:

```markdown
![Project preview](https://github.com/your-username/your-repository/blob/main/assets/project-preview.png?raw=true)
```

## Usage

The reports and presentation can be viewed directly. Open the Excel workbook or CSV in spreadsheet software for data inspection. This repository currently contains analysis deliverables rather than a packaged application or end-to-end model, so there is no application setup command.
