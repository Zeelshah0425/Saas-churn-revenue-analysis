# SaaS Customer Churn & Revenue Impact Analysis

7,043 subscription customers. A 26.54% churn rate. $1.67 million walking out the door every year. I wanted to understand what was actually driving that number and what it would take to change it.

---

## What this project is about

Churn is one of those metrics that looks manageable as a percentage until you convert it into dollars. I built this to go beyond the headline rate and figure out which customer behaviors and contract structures were actually predictive of churn, then quantify what different levels of retention improvement would mean financially.

The methodology follows how an FP&A team would approach this kind of problem. Start with the data, segment it across the dimensions that matter, run statistical analysis to understand the relationships, then build a financial model that translates the findings into revenue numbers a business can act on.

Two questions drove the work:

What are the strongest predictors of churn in a subscription business? And what is the actual financial case for investing in retention across realistic improvement scenarios?

---

## Links

Dashboard: [Tableau Public](https://public.tableau.com/app/profile/zeel.shah4970/viz/SaaSCustomerChurnRevenueImpactAnalysisZeelShah/ChurnRevenueAnalysis)

Dataset: [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## Tools

Microsoft Excel for all the analysis including data cleaning, pivot segmentation, regression modeling, and the revenue sensitivity model. Tableau Public for the dashboard. The Analysis ToolPak handles the correlation matrix and regression output inside Excel.

Statistical methods used: descriptive statistics, correlation analysis, multivariate linear regression, scenario analysis, and sensitivity modeling.

---

## The dataset

7,043 customer records with 21 variables. The key ones for this analysis were tenure in months, monthly charges, contract type (month-to-month, one year, or two year), payment method, and the churn flag.

A few things worth noting about the data preparation. The raw data went into a locked RAW_DATA tab that never gets touched. All analysis happens in a WORKING_DATA copy. This sounds like a small thing but it matters when you need to verify a number or trace back an unexpected result.

TotalCharges had some blank values for customers with zero tenure. Those were converted to zero rather than left as blanks so they would not cause errors in the analysis. Three helper columns were added: ChurnNumeric converting Yes and No to 1 and 0 for regression, ContractNumeric converting contract types to 0, 1, and 2, and AnnualRevenueLost calculated as monthly charges times 12 for churned customers only.

One thing I caught during the build: an early version of AnnualRevenueLost was referencing the TotalCharges column instead of MonthlyCharges. Multiplying a customer's entire historical spend by 12 dramatically overstates what was actually lost. Catching that before the analysis ran is the kind of thing that makes a difference in whether the output is trustworthy.

---

## What the analysis found

### Baseline numbers

Before segmenting anything, seven numbers anchor the entire project.

7,043 total customers. 1,869 churned. 26.54% churn rate. Average monthly charge of $64.76. Average tenure of 32.37 months for the full base, 17.98 months for churned customers, and 37.57 months for retained ones. That last comparison already tells a story before any pivot table is built. Customers who left did so in under 18 months on average. Customers who stayed averaged over three years.

At $64.76 average monthly charge, the 1,869 churned customers represent $1,669,570 in annualized revenue lost. That is 30.5% of total active revenue gone every year.

### Pivot table findings

Four pivot tables cut the data across the dimensions that matter most.

Contract type showed the sharpest divide of anything in the dataset. Month-to-month customers churn at 42.71%. One-year contracts come in at 11.27%. Two-year contracts at 2.83%. That is a 15x difference between the extremes. If there is one finding in this project that directly informs a business decision, it is that one. Contract migration campaigns pay for themselves quickly at those rates.

Tenure cohorts showed a clear lifecycle pattern. Customers in their first year churn at 47.44%. That drops to 28.71% in year two, 20.39% in years two through four, and 9.51% beyond four years. Nearly half of new customers leave before their first anniversary. The first 12 months is where retention investment has the most leverage.

Revenue lost by tenure bucket produced a counterintuitive finding. New customers churn at the highest rate but long-tenure customers represent the highest financial loss per person. A churned customer who had been around 48 or more months represents $1,106 in annualized revenue lost on average, versus $798 for a customer who left in their first year. They pay more per month. The math follows from that. Retention strategy needs to think about these two groups differently.

Payment method showed a pattern that is easy to act on. Electronic check customers churn at 45.29%. Automatic payment customers, whether bank transfer or credit card, come in at 15 to 16 percent. That gap likely reflects both selection effects and the friction of manual payments. Incentivizing a switch to automatic payment is a straightforward intervention.

### Regression analysis

Before running regression I built a correlation matrix across the four variables: tenure, monthly charges, contract type numerically encoded, and the churn flag. Contract type had the strongest correlation with churn at -0.397, followed by tenure at -0.352. Monthly charges showed a positive correlation at 0.193, meaning higher charges correlate with more churn rather than less.

The regression used those three variables as predictors of the binary churn outcome. A note on methodology: logistic regression is technically more appropriate for a binary dependent variable. I used a linear probability model here for two reasons. The coefficients express directly as percentage point changes in churn probability, which is easier to communicate to a non-technical audience than log-odds units. And with a binary outcome mean around 0.265, well away from 0 or 1, the two approaches produce directionally identical findings and the same variable importance ranking.

Results: R-squared of 0.224, F-statistic of 677.13, all three predictors significant at p below 0.001.

Contract type had the largest effect with a coefficient of -0.0958. Each step up in contract tier reduces predicted churn probability by 9.58 percentage points. Moving a customer from month-to-month to a two-year contract reduces it by 19.16 points, which is nearly three quarters of the baseline churn rate.

Tenure reduced churn by 0.53 percentage points per additional month. Small per unit but the compounded effect over 24 months is 12.7 percentage points.

Monthly charges increased churn by 0.37 percentage points per dollar. This is the most surprising coefficient in the model. Higher-paying customers are more likely to leave, not less. That is the opposite of what most businesses assume about their premium subscribers. Whether it reflects price sensitivity or unmet expectations at higher spend levels, it is worth investigating.

The R-squared of 0.224 means the model explains 22% of churn variance. That leaves 78% unexplained by these three variables. Internet service type, tech support subscription, online security, and paperless billing are all in the dataset and would likely push the R-squared higher. The limitation is documented rather than hidden, and the analysis is honest about what a three-variable model can and cannot tell you.

### Revenue model

The sensitivity model takes the baseline churn numbers and works out what different retention improvement scenarios mean in dollar terms.

At a 5% reduction in churn, 93 customers are retained and $72,274 in annual revenue is recovered. At 10%, 187 customers and $145,325. At 15%, 280 customers and $217,599. At 20%, 374 customers and $290,650.

The two-variable sensitivity matrix adds a pricing dimension, showing revenue recovery across combinations of churn reduction and price increase. The finding there is that churn reduction generates roughly 3.5 times more revenue recovery than an equivalent price increase. A 20% churn reduction with no price change recovers $290,650. A 20% price increase with only 5% churn reduction recovers $83,115. Keeping customers matters more than charging them more, at least at the scales in this dataset.

The AnnualRevenueLost calculation uses monthly charges times 12 as a standardized proxy. The actual revenue impact depends on how long a retained customer would have stayed, which would require survival analysis to model precisely. The proxy gives a consistent basis for comparison across scenarios even if the absolute numbers are conservative.

---

## The Tableau dashboard

Three views on one dashboard.

A bar chart showing churn rate by contract type. The 15x difference between month-to-month and two-year is the first thing anyone sees when they open the dashboard, which is the right order of emphasis.

A bar chart showing revenue lost to churn by tenure bucket. This one makes the counterintuitive finding visible: the 0 to 12 month bar is the tallest in absolute dollars but the per-customer loss increases with tenure.

A heat map showing the two-variable sensitivity matrix from the revenue model. Churn reduction scenarios on one axis, price increase scenarios on the other, annual revenue recovery in the cells.

---

## Honest caveats

The dataset is the IBM Telco churn dataset from Kaggle, which is widely used. The differentiation here is in the depth of analysis rather than the data source. Most analyses of this dataset stop at basic churn rates. The regression, the per-customer revenue breakdown by tenure, the two-variable sensitivity model, and the distinction between new customer volume risk and long-tenure value risk are not things you typically see done with it.

The linear probability model limitation is noted above. A production churn model would use logistic regression or a gradient-boosted classifier with more features. This analysis is designed to be interpretable and to surface business insights, not to maximize predictive accuracy.

---

## Repository structure

```
saas-churn-revenue-analysis/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── analysis/
│   └── Churn_Analysis_ZeelShah.xlsx
│       ├── RAW_DATA
│       ├── WORKING_DATA
│       ├── PIVOT_ANALYSIS
│       ├── REGRESSION
│       └── REVENUE_MODEL
│
└── README.md

Dashboard on Tableau Public, link above.
```

---

## About

Zeel Shah. Finance background with an MSBA from UC Davis. CFA Level II candidate. Looking for financial analyst and data analyst roles in the Bay Area.

[LinkedIn](https://linkedin.com/in/zeelshah0425) · [GitHub](https://github.com/Zeelshah0425) · zeelshah0425@gmail.com
