# SQL-Driven Customer Segmentation and Retention Strategy

## Project Overview

An end-to-end customer analytics project focused on understanding
customer value, loyalty, promotional dependency, and retention
opportunities for a D2C fashion brand.

The project analyzes 3,900 customers using Python, PostgreSQL,
and Power BI to translate customer data into actionable business
strategies.

## Business Objectives

- Identify high-value and genuinely loyal customers.
- Understand the relationship between discounts and customer value.
- Develop a behavior-based customer segmentation framework.
- Identify opportunities to improve retention and profitability.
- Recommend data-driven promotional and marketing strategies.

## Tools & Technologies

- Python — Data cleaning, feature engineering and statistical analysis
- Pandas & NumPy — Data manipulation
- PostgreSQL — Customer segmentation and business analytics
- Supabase — Database management
- Power BI — Interactive dashboard and visualization
- Jupyter Notebook — Exploratory data analysis

## Project Workflow

1. Data auditing and cleaning
2. Exploratory Data Analysis (EDA)
3. Feature engineering
4. Evaluation of alternative loyalty definitions
5. SQL-based customer segmentation
6. Statistical hypothesis testing
7. Dashboard development
8. Business recommendations and retention strategy

## Customer Segmentation

The analysis classified 3,900 customers into four segments:

| Customer Segment | Customers |
| --- | ---: |
| True Loyalists | 327 |
| Subsidised Volume | 935 |
| Organic Small Spenders | 813 |
| Marginal Customers | 1,825 |
| Total | 3,900 |

A behavior-based loyalty framework was developed using four signals:

- Full-price purchasing behavior
- Purchase frequency
- Customer satisfaction
- Preference for expedited shipping

## Key Findings

- The highest-value customer quintile accounts for 43.1% of
  estimated revenue.
- Subsidised Volume customers represent 24% of the customer
  base and 41.8% of estimated revenue.
- Promotional allocation shows little alignment with
  estimated customer value.
- A traditional value-based loyalty definition showed a
  revenue correlation of 0.74, highlighting circularity.
- The alternative behavioral definition showed a near-zero
  linear correlation with revenue.
- Statistical testing identified demographic and geographic
  patterns that were potentially misleading.

## Business Impact

The analysis identified a potential annual margin recovery
opportunity of $96,052 across a targeted cohort of 500 customers,
assuming a 20% discount depth.

- Estimated annual margin opportunity: $96,052
- Target customer cohort: 500
- Estimated margin opportunity per customer: $192
- Estimated break-even churn: 30.1%

These figures represent modeled opportunities, not realized
business outcomes.

## Recommended Retention Strategy

- Gradually reduce discounts for selected customers.
- Conduct a controlled experiment using 350 treatment customers
  and 150 holdout customers.
- Monitor repeat purchase rate, gross margin, and customer
  satisfaction.
- Prioritize behavioral segmentation over demographic targeting.
- Avoid geographic or category-based interventions without
  sufficient statistical evidence.

## Repository Structure

| Folder | Description |
| --- | --- |
| data/ | Customer datasets and feature dictionary |
| notebooks/ | Data analysis and feature engineering |
| sql/ | Segmentation queries and analytical views |
| query_outputs/ | SQL analysis results |
| dashboardcsv/ | Processed dashboard data |
| dashboard/ | Power BI dashboard and PDF |
| deliverables/ | Executive summary and retention playbook |

## Project Deliverables

- [Power BI Dashboard (PDF)](dashboard/sql_dashboard.pdf)
- [Executive Summary](deliverables/executive_summary.pdf)
- [Retention Playbook](deliverables/retention_playbook.pdf)

## Limitations

The dataset does not contain transaction timestamps,
observed churn labels, or pricing experiment results.
Therefore, customer tenure, lifetime revenue, and financial
opportunities are estimated using available data and
explicit assumptions.

The proposed retention strategy requires experimental
validation before implementation.

## Conclusion

This project demonstrates how SQL, Python, statistical
analysis, and business intelligence can be combined to
identify customer segments, evaluate promotional efficiency,
and develop evidence-based retention strategies.
