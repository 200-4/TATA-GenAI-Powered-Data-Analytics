# Exploratory Data Analysis: Delinquency Prediction

## 1. Introduction
This review assesses the supplied customer-level data for data quality, missingness, and potential early indicators of `Delinquent_Account` (1 = delinquent). The findings are exploratory: they do not establish causal effects or model-ready predictive value.

## 2. Dataset overview
- **Records:** 500 customers; `Customer_ID` is unique (no duplicate IDs observed).
- **Target:** `Delinquent_Account` has 80 positives and 420 negatives (16% positive rate), so evaluation should account for class imbalance.
- **Fields:** Customer ID; numeric demographics/financial features (`Age`, `Income`, `Credit_Score`, `Credit_Utilization`, `Missed_Payments`, `Loan_Balance`, `Debt_to_Income_Ratio`, `Account_Tenure`); categorical employment, card type, location; and six monthly payment-status fields.
- **Notable consistency issues:** employment values split the same apparent category across `Employed`, `employed`, and `EMP` (240 records combined); standardize only after confirming they mean the same thing. Credit utilization ranges from 0.05 to 1.026; values above 1 may be valid over-limit use or data/definition issues. Credit scores range from 301 to 847, plausible for a common scoring scale but confirm the score definition. Account tenure includes zero, which may mean a new account.
- **Outlier check:** no additional extreme numeric values were validated as errors from ranges alone; investigate values against source definitions before excluding them.

## 3. Missing data and treatment- `Income`: 39/500 (7.8%) missing.
- `Loan_Balance`: 29/500 (5.8%) missing.
- `Credit_Score`: 2/500 (0.4%) missing.
- Other listed fields have no blanks in the workbook.

| Issue | Recommended handling | Reason |
|---|---|---|
| Income missing (39; 7.8%) | The companion CSV contains seeded, reproducible normal draws (seed 42) using observed income mean $108,380 and sample SD $53,663, rejection-sampled within observed range $15,404?$199,943. Keep `Income_Imputed` flag; for production modeling prefer multiple imputation or train-fold-only predictive imputation, and include an imputation indicator. | Generates realistic, positive-range values as requested while preserving which rows were imputed; single synthetic draws understate uncertainty and must not be treated as observed income. |
| Loan balance missing (29; 5.8%) | Median imputation, preferably within relevant product/segment or via a train-fold model; add a missingness flag. | Robust to skew and small missing fraction. Check whether missingness itself reflects a process before imputation. |
| Credit score missing (2; 0.4%) | Median imputation (or remove the two records if operationally acceptable); retain a missingness flag. | Negligible missing fraction makes a simple robust treatment sufficient. |

No column has excessive missingness that justifies dropping it. For credit-utilization data there are **no missing values** here. If missing values arise in future data, first investigate why they are absent; then use a median or segment-specific median as a baseline, or train-fold predictive/multiple imputation when justified. Preserve a missingness indicator. Do not cap or remove the four values above 1 until the utilization definition and source data are checked.

## 4. Findings and risk indicators
- **Top three provisional numeric associations by absolute point-biserial correlation with the target:** income (+0.045), account tenure (?0.040), and credit score (+0.035). These are extremely weak associations, not reliable predictors. The direction is also counterintuitive for income and credit score (delinquent customers have slightly higher observed means); treat this ranking as a screening result, not a validated feature ranking.
- The common expected indicators show little separation in this extract: missed-payment count correlation ?0.026 (means 2.85 delinquent vs 2.99 non-delinquent); utilization +0.034 (means 0.507 vs 0.489); debt-to-income +0.034 (means 0.306 vs 0.297); loan balance ?0.004. Threshold examples are similarly unconvincing: utilization ?0.70 has 69 records and 15.9% delinquency, near the overall 16% rate; ?0.80 has 33 records and 15.2% delinquency.
- Monthly statuses also lack a stable risk gradient: the delinquency rate by `Month_1` is 11.3% for Late, 16.5% Missed, and 19.8% On-time; in `Month_4`, it is 19.3% Late, 16.9% Missed, and 11.3% On-time. Such reversals warrant validation of labels, observation windows, and data generation.
- **Potential early-warning indicators to validate with time-ordered data:** repeated recent missed/late payments, rising utilization or utilization near/above limit, high debt burden, and worsening credit score. They are conventional candidate signals, but this sample does not demonstrate consistent predictive relationships for them.
- Before modeling, verify whether `Missed_Payments` and `Month_1`?`Month_6` overlap the target period; using contemporaneous or post-outcome fields could leak the label. Assess source definitions, label construction, missingness mechanisms, subgroup stability, and temporal holdout performance. With only 80 positive examples and weak univariate associations, do not claim that any variable is predictive without cross-validation and calibration/precision-recall assessment.

### Initial data quality observations (4 sentences)
The dataset has 500 unique customer records and a 16% delinquency rate, with no duplicate IDs observed. Missingness is concentrated in income (7.8%) and loan balance (5.8%), while credit score has only two missing values. Employment categories are inconsistently labeled, and four utilization values exceed 1, requiring source-definition checks. The expected relationships between payment stress measures and delinquency are weak or reversed in places, so label timing and feature definitions should be validated before modeling.

## 5. AI and GenAI usage
GenAI assisted in structuring the exploratory review and proposing candidate treatments; all numeric summaries above were calculated directly from the workbook. Example prompts: ?Summarize missingness, outliers, and data consistency issues?; ?Rank numeric fields by their association with delinquency and flag counterintuitive results?; ?Recommend missing-value treatment for income, loan balance, and credit score.? Synthetic incomes were generated programmatically with Python's seeded normal random generator, not invented by GenAI, and are clearly flagged in the companion CSV.

## 6. Conclusion and next steps
Treat the dataset as a screening extract rather than evidence of a reliable delinquency model: the candidate features have weak target associations and some directions are surprising. Confirm target and feature timing, standardize verified category variants, check utilization values against source rules, then build a leakage-safe baseline with imputation fitted within training folds and evaluate on a time-based holdout. Review the imputation flags and compare model results with and without imputed rows.

