# FitnessHub Subscription Analytics — Power BI

## Project Overview
This project is part of TripleTen's Sprint 7: Advanced Business Analytics. It examines customer retention, future subscription revenue, and customer acquisition cost (CAC) recovery using Power BI and DAX.

## Data Model
The analysis uses the customers and transactions tables from `Fitness_Subscriptions_Dataset.xlsx` and a calendar table (`dim_date`). The intended model connects customers to transactions by Customer ID and the calendar to transactions by transaction date.

![Data Model](screenshots/data_model.png)

## 1. Customer Cohort Analysis
The cohort matrix groups customers by subscription start month and displays retention by months since acquisition. Retention is measured as active customers divided by the original cohort size. Transaction activity is a proxy for subscription retention, not proof of cancellation.

The same dataset's Tableau analysis showed a sharp retention decline around month 3, with approximately 50% remaining active. This is a comparison benchmark; confirm the corresponding Power BI values before treating it as a Power BI finding.

![Customer Cohort Analysis](screenshots/cohort_analysis.png)

## 2. Revenue Forecast
The report visualizes historical monthly subscription revenue and a forward forecast. The assignment specifies a 12-month forecast, 12-month seasonality, a 95% confidence interval, and zero ignored periods.

The Power BI chart thumbnail shows an upward forecast with widening uncertainty. Exact forecast totals and evidence of seasonality cannot be verified from the available thumbnail. These should be confirmed using the Power BI forecast values rather than transferring results from Tableau.

![Revenue Forecast](screenshots/revenue_forecast.png)

## 3. CAC vs. LTV Analysis
The analysis compares cumulative cohort revenue against total customer acquisition costs for the 2024 and 2025 cohorts. Break-even is the first month when cumulative revenue equals or exceeds total CAC.

The Tableau analysis of the same dataset reported revenue-based recovery at month 4 for 2024 and month 6 for 2025. These are comparison benchmarks, not independently verified Power BI results. Confirm the Power BI break-even months using the cohort filter. Revenue-based recovery is not equivalent to profit-based payback.

![CAC vs. LTV](screenshots/cac_vs_ltv.png)

## Business Recommendations
- Investigate early customer attrition and strengthen onboarding and renewal engagement.
- Monitor actual subscription revenue against the forecast and its uncertainty interval.
- Compare acquisition efficiency across cohorts and channels to improve CAC recovery.

## Repository Structure
```text
fitness-subscription-analytics/
  README.md
  report.pbix
  data/
    Fitness_Subscriptions_Dataset.xlsx
  screenshots/
    cohort_analysis.png
    revenue_forecast.png
    cac_vs_ltv.png
    data_model.png
```

## Conclusion
The project combines cohort analysis, revenue forecasting, and acquisition cost recovery to support subscription business decisions. Exact Power BI findings require validation against the full report; the available screenshots are thumbnails and do not establish all numerical results.
