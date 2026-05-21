# Customer-Shopping-Behavior-Analytics
End-to-end customer shopping behavior analytics project using Python, Pandas, PostgreSQL, SQL, and Power BI. Performed data cleaning, feature engineering, KPI analysis, customer segmentation, and dashboard reporting to generate business insights focused on revenue growth, retention, and decision-making.

# Project Overview

Businesses collect massive amounts of customer transaction data but often fail to convert it into actionable business decisions.

This project analyzes customer shopping behavior data to identify:

- High-value customer segments
- Revenue-driving product categories
- Discount effectiveness
- Subscription impact on customer spending
- Customer purchasing patterns
- Retention opportunities
- Business growth insights

The project follows a complete analytics workflow from raw data cleaning to dashboard-driven business recommendations.

# Business Problem

The business lacked clarity on:

- Which customers contribute the highest revenue
- Whether discounts actually improve sales performance
- Which products customers prefer most
- How subscription programs impact customer value
- Which customer groups should be targeted differently
- How purchasing frequency affects retention opportunities

Without proper analytics:

- Marketing spend becomes inefficient
- Discounts reduce margins unnecessarily
- High-value customers remain unidentified
- Business decisions become assumption-driven instead of data-driven

This project solves these issues through structured analytics and business intelligence reporting.

# Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data Cleaning & Analysis |
| Pandas | EDA & Preprocessing |
| PostgreSQL | Data Storage & Querying |
| SQL | Business Analytics |
| Power BI | Dashboarding & Visualization |
| Power Query | Data Transformation |
| DAX | KPI & Metric Calculations |

# Project Workflow

```text
Raw Dataset
   ↓
Data Cleaning & Preprocessing
   ↓
Feature Engineering
   ↓
PostgreSQL Integration
   ↓
SQL Business Analysis
   ↓
Power BI Dashboarding
   ↓
Business Insights & Recommendations
```

# Data Cleaning & Transformation

The raw dataset contained missing values, redundant columns, and inconsistent formatting that could negatively affect business analysis.

## Key Cleaning Steps

- Handled missing review ratings using category-wise median imputation
- Validated duplicate customer records
- Standardized inconsistent column names
- Removed redundant columns with duplicate business logic
- Converted categorical purchase frequency into numerical metrics
- Created customer age groups for segmentation analysis

## Example

```python
df['Review Rating'] = df.groupby('Category')['Review Rating'].transform(
    lambda x: x.fillna(x.median())
)
```

## Why This Was Important

Using category-wise median instead of global averages preserved category-specific customer behavior while reducing distortion from outliers.

This improved:
- analytical accuracy
- reporting quality
- segmentation reliability

# Feature Engineering

Additional analytical features were created to improve business interpretation.

## Features Created

- Customer age segmentation
- Purchase frequency conversion
- Customer behavioral categorization
- Subscription-based comparisons

## Example

```python
labels = ['Young Adult', 'Adults', 'Middle-aged', 'Senior']

df['age_group'] = pd.qcut(
    df['age'],
    q=4,
    labels=labels
)
```

## Business Impact

These engineered features enabled:

- targeted customer analysis
- personalized marketing insights
- customer retention analysis
- behavior-driven segmentation

# SQL Business Analysis

SQL was used to solve real business questions and generate actionable insights.

## Key Analyses Performed

- Revenue analysis by customer segment
- Subscription impact analysis
- Product performance analysis
- Discount effectiveness evaluation
- Shipping behavior comparison
- Customer segmentation analysis
- Purchase frequency analysis

## Example SQL Query

```sql
SELECT 
    gender,
    SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender;
```

## Why SQL Was Important

SQL enabled scalable business querying and transformed raw transactional data into structured decision-making insights.

# Power BI Dashboard

An interactive Power BI dashboard was built to help stakeholders monitor KPIs and customer behavior trends visually.

## Dashboard Features

- Revenue KPI Cards
- Customer Segmentation Visuals
- Product Performance Charts
- Subscription Analysis
- Discount Impact Analysis
- Purchase Trend Visualizations
- Interactive Filtering & Drill-through

# Key Business Insights

## Revenue Optimization
- Identified customer groups contributing the highest revenue
- Detected spending patterns across different customer segments

## Subscription Impact
- Analyzed whether subscribed customers spend more consistently

## Discount Strategy
- Evaluated whether discounts increase actual purchasing value or only reduce margins

## Product Insights
- Identified highly rated and high-performing product categories

## Customer Retention
- Segmented customers into new, returning, and loyal groups for targeted business strategies

# Business Recommendations

## 1. Optimize Discount Strategy
Avoid blanket discounting and target high-response customer groups instead.

## 2. Invest in Subscription Programs
Subscribed customers showed stronger purchasing consistency and retention potential.

## 3. Prioritize High-Rated Products
Promote highly rated products more aggressively to improve conversion rates.

## 4. Use Customer Segmentation Strategically
Different customer groups require different marketing and retention approaches.

## 5. Improve Retention Campaigns
Focus on repeat customers and loyalty-based engagement strategies.

# Challenges Faced

| Challenge | Solution |
|---|---|
| Missing review ratings | Category-wise median imputation |
| Duplicate validation | Duplicate detection using Pandas |
| Inconsistent column names | Standardized formatting |
| Difficult-to-analyze text frequencies | Numerical frequency mapping |
| Weak customer segmentation | Feature engineering techniques |
| Lack of scalable querying | PostgreSQL integration |

# Project Outcome

This project successfully transformed raw customer shopping data into business-focused analytical insights.

The project demonstrates:

- End-to-end analytics workflow
- Data cleaning & preprocessing
- SQL-based business analysis
- Dashboard development
- KPI tracking
- Business storytelling
- Decision-making through analytics

# Dashboard Preview

_Add Power BI screenshots here_

Example:

```md
![Dashboard Preview](images/dashboard.png)
```

# Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- SQL Querying
- Data Modeling
- Dashboard Development
- Business Intelligence
- KPI Analysis
- Customer Segmentation
- Analytical Thinking
- Revenue Analysis

---

# Author

Ekta Chowdhury

Data Analytics | SQL | Python | Power BI | Business Intelligence | PostgreSQL | Pandas
