# SaaS Customer Churn & Revenue Impact Analysis

### How much revenue is walking out the door — and what can actually be done about it?

---

## Why I Built This

Churn is one of those metrics that sounds manageable until you quantify it. I wanted to go beyond the usual "26% churn rate" headline and actually understand what's driving it and what it costs in real dollars.

So I took a subscription customer dataset, ran it through pivot segmentation, correlation analysis, and multivariate regression, and then built a financial sensitivity model to quantify what different levels of churn reduction would actually recover in annual revenue. The goal was to produce something that looks and feels like an FP&A deliverable — not a data science exercise.

Two questions drove the entire analysis:

1. **What behavioral and contractual factors actually predict churn — and how strongly?**
2. **What's the financial case for investing in retention — across realistic improvement scenarios?**

---

## Links

**Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/zeel.shah4970/viz/SaaSCustomerChurnRevenueImpactAnalysisZeelShah/ChurnRevenueAnalysis)

**Dataset:** [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## Tools & Techniques

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data cleaning, pivot table analysis, regression modeling, sensitivity analysis |
| Excel Analysis ToolPak | Correlation matrix, multivariate linear regression |
| Tableau Public | Interactive executive dashboard |

**Statistical Methods:** Descriptive statistics · Correlation analysis · Multivariate linear regression · Scenario & sensitivity analysis

---

## Dataset

**Source:** [IBM Telco Customer Churn Dataset — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

**Size:** 7,043 customer records · 21 variables

**Key Variables Used:**

| Variable | Type | Description |
|----------|------|-------------|
| tenure | Numeric | Months as an active customer |
| MonthlyCharges | Numeric | Monthly subscription charge (USD) |
| TotalCharges | Numeric | Cumulative charges over customer lifetime |
| Contract | Categorical | Month-to-month / One year / Two year |
| PaymentMethod | Categorical | Electronic check / Mailed check / Bank transfer / Credit card |
| Churn | Binary | Whether the customer churned (Yes/No) |

**Data Cleaning Steps:**
- Separated raw data from working data across distinct Excel sheets to preserve source integrity
- Converted TotalCharges blanks to zero for new customers (tenure = 0) using VALUE() conversion
- Created ChurnNumeric (1 = churned, 0 = retained) for quantitative modeling
- Created ContractNumeric (0 = month-to-month, 1 = one year, 2 = two year) for regression
- Created TenureBucket segmentation (0–12, 13–24, 25–48, 48+ months) for cohort analysis
- Created AnnualRevenueLost (MonthlyCharges × 12 for churned customers) for financial modeling

---

## Methodology

### Phase 1 — Baseline Metrics & Data Preparation

Established seven baseline metrics to anchor all subsequent analysis:

| Metric | Value |
|--------|-------|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Churn Rate | 26.54% |
| Avg Monthly Charge | $64.76 |
| Avg Annual Revenue Per Customer | $777.14 |
| Total Annual Revenue (Active Base) | $5,473,399 |
| Annual Revenue Lost to Churn | $1,669,570 |

**Headline finding at baseline:** $1.67M in annualized revenue — representing 30.5% of total active revenue — is lost to churn annually. This framing immediately elevates churn from an operational metric to a strategic financial priority.

---

### Phase 2 — Pivot Table Segmentation Analysis

Four pivot tables were constructed to segment churn behavior across key dimensions:

**Pivot 1 — Churn Rate by Contract Type**

| Contract Type | Total Customers | Churned | Churn Rate |
|---------------|----------------|---------|------------|
| Month-to-month | 3,875 | 1,655 | 42.71% |
| One year | 1,473 | 166 | 11.27% |
| Two year | 1,695 | 48 | 2.83% |

Month-to-month customers churn at **15x the rate** of two-year contract customers — identifying contract type as the single most powerful retention lever in the dataset.

**Pivot 2 — Churn Rate by Tenure Bucket**

| Tenure Cohort | Total Customers | Churned | Churn Rate |
|---------------|----------------|---------|------------|
| 0–12 months | 2,186 | 1,037 | 47.44% |
| 13–24 months | 1,024 | 294 | 28.71% |
| 25–48 months | 1,594 | 325 | 20.39% |
| 48+ months | 2,239 | 213 | 9.51% |

Churn follows a consistent lifecycle decay pattern. Nearly one in two new customers churns before their first anniversary — identifying the first 12 months as the critical retention window where intervention has the highest impact.

**Pivot 3 — Annual Revenue Lost by Tenure Bucket**

| Tenure Cohort | Annual Revenue Lost | Churned Customers | Avg Loss Per Customer |
|---------------|-------------------|-------------------|-----------------------|
| 0–12 months | $827,451 | 1,037 | $797.93 |
| 13–24 months | $276,979 | 294 | $942.11 |
| 25–48 months | $329,550 | 325 | $1,014.00 |
| 48+ months | $235,589 | 213 | $1,106.05 |
| **Total** | **$1,669,570** | **1,869** | — |

A critical counterintuitive finding: while new customers churn at the highest rate, long-tenure customers (48+ months) represent the greatest financial loss per customer at $1,106 annually versus $798 for new customers. This finding argues for a two-track retention strategy — volume intervention for new customers and high-touch retention for long-tenure, high-value accounts.

**Pivot 4 — Churn Rate by Payment Method**

| Payment Method | Total Customers | Churned | Churn Rate |
|----------------|----------------|---------|------------|
| Electronic check | 2,365 | 1,071 | 45.29% |
| Mailed check | 1,612 | 308 | 19.11% |
| Bank transfer (automatic) | 1,544 | 258 | 16.71% |
| Credit card (automatic) | 1,522 | 232 | 15.24% |

Electronic check customers churn at nearly 3x the rate of automatic payment customers — suggesting that payment friction and lower commitment levels among manual payers is a meaningful churn signal. Incentivizing automatic payment enrollment represents a low-cost, high-impact operational intervention.

---

### Phase 3 — Statistical Analysis

#### Correlation Matrix

Prior to regression, a correlation matrix was computed across four numeric variables to validate variable selection and confirm directional expectations:

| Variable | Correlation with Churn (r) | Direction |
|----------|--------------------------|-----------|
| Contract Type | -0.397 | Stronger contracts → less churn |
| Tenure | -0.352 | Longer tenure → less churn |
| Monthly Charges | +0.193 | Higher charges → more churn |

Contract type and tenure showed the strongest correlations with churn, both negative and directionally consistent with business expectations. Monthly charges showed a positive correlation — an early signal of price sensitivity among higher-paying subscribers that warranted further investigation in the regression model.

#### Multivariate Linear Regression

A Linear Probability Model was constructed using three independent variables — tenure, monthly charges, and contract type (numerically encoded) — to quantify the independent effect of each predictor on churn probability.

**Model Selection Note:** Logistic regression is technically more appropriate for binary dependent variables. A Linear Probability Model was selected for this analysis for two deliberate reasons: (1) interpretability — coefficients express directly as percentage point changes in churn probability, which is more actionable for business stakeholders than log-odds units; and (2) convergence — with a binary outcome mean of 0.265, well away from 0 or 1, LPM and logistic regression produce directionally identical findings and variable importance rankings. A production-grade model would use logistic regression or a gradient-boosted classifier with additional features.

**Regression Summary Output:**

| Metric | Value |
|--------|-------|
| R Square | 0.224 |
| Adjusted R Square | 0.224 |
| F-Statistic | 677.13 |
| Significance F | ~0.000 |
| Observations | 7,043 |

**Coefficients:**

| Variable | Coefficient | P-Value | Interpretation |
|----------|-------------|---------|----------------|
| Intercept | +0.2622 | ~0.000 | 26.22% baseline churn probability for a new month-to-month customer |
| Tenure | -0.0053 | 4.36E-78 | Each additional month reduces churn probability by 0.53 percentage points |
| Monthly Charges | +0.0037 | 1.92E-103 | Each additional dollar increases churn probability by 0.37 percentage points |
| Contract Type | -0.0958 | 5.14E-33 | Each contract tier upgrade reduces churn probability by 9.58 percentage points |

**Key Regression Observations:**

**1. Contract type is the dominant retention lever.**
With the largest coefficient of all three predictors (-0.0958), contract type exerts the strongest independent effect on churn. Moving a customer from month-to-month to a one-year contract reduces predicted churn probability by 9.58 percentage points. A two-year contract reduces it by 19.16 percentage points — nearly three quarters of the baseline churn rate. This finding has immediate strategic implications: contract upgrade campaigns targeting month-to-month customers represent the highest-leverage retention investment available.

**2. Tenure reduces churn gradually but significantly.**
Each additional month reduces churn probability by 0.53 percentage points. While modest per unit, the compounded effect is substantial — a 24-month customer is predicted to be 12.7 percentage points less likely to churn than a new customer, holding all else constant. This reinforces the finding that early lifecycle engagement is the most urgent operational priority: customers who survive the first 12 months dramatically improve their long-term retention profile.

**3. Higher monthly charges increase churn — a counterintuitive and strategically important finding.**
Monthly charges showed a statistically significant positive relationship with churn (coefficient +0.0037, p ≈ 0). This challenges the common assumption that high-paying customers are more committed. The data suggests premium subscribers exhibit greater price sensitivity and higher churn risk. A customer paying $100/month carries a predicted churn probability approximately 13.3 percentage points higher than one paying $64/month, holding tenure and contract type constant. This finding warrants further investigation into whether premium tier pricing is aligned with perceived value delivery.

**4. R² of 0.224 reflects the inherent complexity of behavioral churn data.**
The model explains 22.4% of churn variance. The F-statistic of 677.13 with Significance F ≈ 0 confirms the model is highly statistically valid despite the moderate R². The remaining 78% of unexplained variance reflects churn drivers not captured in this three-variable specification — including service quality, support ticket history, product usage intensity, and competitive pricing exposure. A more complete model incorporating internet service type, online security subscription status, tech support access, and paperless billing — all available in this dataset — would likely increase R² to 35–40% based on their observed correlations with churn in the segmentation analysis.

---

### Phase 4 — Revenue Impact & Sensitivity Model

#### Churn Reduction Scenarios

| Scenario | Customers Retained | Monthly Revenue Recovered | Annual Revenue Recovered | % of Lost Revenue Recovered |
|----------|-------------------|--------------------------|--------------------------|----------------------------|
| 5% Churn Reduction | 93 | $6,023 | $72,274 | 1.32% |
| 10% Churn Reduction | 187 | $12,110 | $145,325 | 2.66% |
| 15% Churn Reduction | 280 | $18,133 | $217,599 | 3.98% |
| 20% Churn Reduction | 374 | $24,221 | $290,650 | 5.31% |

#### Two-Variable Sensitivity Matrix — Annual Revenue Recovery ($)

|  | 0% Price Increase | 10% Price Increase | 15% Price Increase | 20% Price Increase |
|--|--|--|--|--|
| **5% Churn Reduction** | $72,274 | $75,888 | $79,501 | $83,115 |
| **10% Churn Reduction** | $145,325 | $152,592 | $159,858 | $167,124 |
| **15% Churn Reduction** | $217,599 | $228,479 | $239,359 | $250,239 |
| **20% Churn Reduction** | $290,650 | $305,183 | $319,716 | $334,248 |

**Strategic insight from sensitivity model:** Churn reduction generates 3.5x more revenue recovery than equivalent price increases alone. A 20% churn reduction with no price change ($290,650) outperforms a 20% price increase with only 5% churn reduction ($83,115) by a factor of 3.5x. The highest-value combined intervention — 20% churn reduction paired with a 20% price increase — recovers $334,248 annually, representing 20% of total revenue currently lost to churn.

The most operationally balanced scenario is **10% churn reduction + 10% price increase**, recovering $152,592 annually — achievable through contract upgrade campaigns targeting month-to-month customers combined with selective pricing adjustments for new subscribers.

---

## Key Findings Summary

**Finding 1 — Contract type drives a 15x churn rate difference**
Month-to-month customers churn at 42.71% versus 2.83% for two-year contract customers. Contract migration is the single highest-leverage retention intervention available.

**Finding 2 — The first 12 months is the critical retention window**
47.44% of customers churn in their first year, dropping to 9.51% beyond 4 years. Early lifecycle engagement programs have the highest potential return on investment.

**Finding 3 — $1.67M in annual revenue is lost to churn, with long-tenure customers representing the highest value at risk**
While new customers churn at the highest rate, long-tenure customers (48+ months) represent $1,106 in annualized revenue loss per customer versus $798 for new customers — arguing for a two-track retention strategy.

**Finding 4 — Electronic check customers churn at 3x the rate of automatic payment customers**
A low-cost operational intervention — incentivizing automatic payment enrollment — could materially reduce churn without any product or pricing changes.

**Finding 5 — Higher-paying customers are more likely to churn**
Regression analysis identified monthly charges as a statistically significant positive predictor of churn (p ≈ 0), suggesting price sensitivity increases with spend level and that premium tier value delivery warrants further investigation.

---

## Strategic Recommendations

Based on the combined findings of the segmentation, regression, and financial modeling analysis, three interventions are recommended in order of estimated impact:

**1. Contract Upgrade Campaign — Highest Priority**
Target the 3,875 month-to-month customers with incentivized contract upgrade offers. Regression modeling estimates a 9.58 percentage point churn reduction per tier upgrade. Even converting 10% of month-to-month customers to one-year contracts would retain approximately 160 customers and recover ~$148K in annualized revenue.

**2. First-Year Onboarding Investment — High Priority**
The 47.44% first-year churn rate represents the largest single opportunity for volume reduction. Structured onboarding programs, early engagement touchpoints, and proactive support outreach during months 1–6 directly address the lifecycle pattern identified in the cohort analysis.

**3. Automatic Payment Enrollment Incentive — Quick Win**
Electronic check customers churn at 45.29% versus 15–16% for automatic payment customers. A targeted campaign offering a small monthly discount for switching to automatic payment could reduce churn in this high-risk segment with minimal operational cost.

---

## Model Limitations & Future Extensions

- Linear Probability Model used for interpretability; logistic regression would be more statistically rigorous for binary outcomes
- Three-variable model explains 22.4% of churn variance; additional predictors (internet service type, online security, tech support, paperless billing) would increase explanatory power to an estimated 35–40%
- AnnualRevenueLost calculated as MonthlyCharges × 12 — a standardized proxy; actual revenue lost depends on counterfactual tenure which would require survival analysis to model precisely
- Analysis is cross-sectional; a longitudinal panel dataset would enable causal inference rather than correlation-based findings
- Gradient boosted classifier (XGBoost) with full feature set would produce a production-grade churn prediction model suitable for individual-level intervention targeting

---

## Repository Structure

```
saas-churn-revenue-analysis/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv    # Original dataset
│
├── analysis/
│   └── Churn_Analysis_ZeelShah.xlsx             # Full Excel workbook
│       ├── RAW_DATA                              # Original unmodified data
│       ├── WORKING_DATA                          # Cleaned data + helper columns
│       ├── PIVOT_ANALYSIS                        # Four segmentation pivot tables
│       ├── REGRESSION                            # Correlation matrix + regression output
│       └── REVENUE_MODEL                         # Baseline metrics + sensitivity model
│
└── README.md

Dashboard hosted on Tableau Public — link above.
```

---

## About

**Zeel Shah** — Finance & Analytics Professional
MSBA, UC Davis (GPA 3.65) · MBA in Finance, Nirma University · CFA Level II Candidate

[LinkedIn](https://linkedin.com/in/zeelshah0425) · [GitHub](https://github.com/zeel-shah) · zeelshah0425@gmail.com

---

*Built this to sharpen my applied analytics skills and produce something closer to real FP&A work than a typical academic exercise. Used the Telco dataset as a proxy for subscription business dynamics — the churn patterns here translate directly to businesses like streaming platforms, SaaS companies, or any recurring revenue model. Happy to connect if you have questions about the methodology.*
