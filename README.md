# Customer Churn Analysis

Analysis of 7,043 telecom customers to find **who churns, and what to do about it**, using Python, Pandas, SQL (SQLite) and Matplotlib.

**Dataset:** [IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 customers, 21 columns, overall churn rate 26.5%.

## Key findings

| Driver | Higher-churn group | Lower-churn group |
|---|---|---|
| Contract type | Month-to-month: **42.7%** | Two-year: **2.8%** |
| Tenure | New (0–12 months): **47.4%** | Long-term (37–72 months): **11.9%** |
| Online Security | Without: **41.8%** | With: **14.6%** |
| Tech Support | Without: **41.6%** | With: **15.2%** |
| Internet service | Fiber optic: **41.9%** | DSL: **19.0%** |
| Monthly charge | Over $70: **35.4%** | $70 or less: **17.4%** |

- Month-to-month customers churn about **15×** more than two-year customers.
- New customers churn about **4×** more than long-term customers.
- A simple rule-based **RiskScore** flags 36% of customers as high-risk. That group contains **71% of all churners** and churns at 52.7%, compared with 4.1% in the low-risk band.

| | |
|---|---|
| ![Contract](images/churn_by_contract.png) | ![Tenure](images/churn_by_tenure.png) |
| ![Online Security](images/churn_by_online_security.png) | ![RiskScore](images/churn_by_risk_band.png) |

## Recommendations

1. **First-year retention:** onboarding and early check-ins in the first 12 months, when churn is highest.
2. **Contract conversion:** incentives to move month-to-month customers to 1- or 2-year contracts.
3. **Bundle support services:** free trials of Online Security and Tech Support for new and month-to-month customers.
4. **Investigate fiber optic:** high churn on a premium product points to a price or service-quality issue.
5. **Risk-based targeting:** start retention campaigns with the high-RiskScore band.

## Method

1. **Cleaning:** converted `TotalCharges` from text to numeric. Its 11 blank values all belong to tenure-0 customers who haven't been billed yet, so they were set to 0. Checked for nulls and duplicate IDs.
2. **Feature engineering:** tenure segments (0–12 / 13–36 / 37–72 months), high-charge flag (> $70), binary churn flag, RiskScore.
3. **SQL analysis:** loaded the cleaned data into SQLite and computed churn rates by segment with `GROUP BY` and conditional aggregation.
4. **Visualization:** bar charts built directly from the query results.

### RiskScore

| Factor | Points |
|---|---|
| Month-to-month contract | 25 |
| New customer (0–12 months) | 20 |
| No Tech Support | 20 |
| No Online Security | 20 |
| Monthly charge > $70 | 15 |

Score range 0–100; bands: Low 0–30, Medium 31–60, High 61–100.

## Limitations

- Findings are **correlational**, not causal.
- The RiskScore is a hand-weighted heuristic built from the same data it is evaluated on. It needs validation on new data before real use.
- The data is a single snapshot with no time dimension.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook churn_analysis_clean.ipynb
```

The dataset goes in `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`.

## Repository structure

```
├── churn_analysis_clean.ipynb   # full analysis, runs top to bottom
├── data/                        # raw dataset
├── images/                      # charts used in this README
└── requirements.txt
```
