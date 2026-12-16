# Customer Churn Analysis (EDA)

Exploratory data analysis of 3,000 customers of an Irish telecom company
to find out who is leaving, why, and what the company can do about it.

**Tools:** Python, pandas, matplotlib

## Key findings
- **28.2% of customers churned**, costing about **€624k a year** in revenue
- **Contract type is the biggest driver:** month-to-month 46.6% vs two-year 3.1%
- **New customers are most at risk:** 59.4% churn in the first 6 months
- **Support calls are a warning sign:** churn rises from 21% (0 calls) to 49% (4+ calls)
- **Satisfaction has the strongest link to churn** (correlation -0.48)
- County, age and paperless billing have **no real effect**

![Churn by contract](charts/02_contract.png)
![Churn by tenure](charts/03_tenure.png)
![Churn by support calls](charts/04_support_calls.png)
![Correlation](charts/09_correlation.png)

## High-risk segment
Month-to-month customers in their first year with 3+ support calls:
**128 customers with a 73.4% churn rate**, a priority list for the retention team.

## Recommendations
1. Offer incentives to move month-to-month customers onto longer contracts
2. Onboarding programme for the first 6 months
3. Escalate customers with 3+ support calls
4. Encourage Direct Debit payments
5. Review Fibre pricing and service quality

## Data quality steps
- Removed 15 duplicate rows
- Standardised inconsistent text (e.g. "month-to-month" vs "Month-to-month", " Dublin ")
- Converted total_charges from text to numbers (blank for new customers, set to 0)
- Kept 150 missing satisfaction scores as missing (5% of the data) rather than guessing

## Project structure
- `Customer_Churn_Analysis.ipynb` – full analysis
- `charts/` – all charts
- `data/telecom_customers.csv` – raw dataset
