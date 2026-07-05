# Customer Analysis of a Logistics Company using Power BI

## Project Overview

This project analyses customer performance for a logistics company using Microsoft Power BI. The dashboard provides management with actionable insights into customer revenue, profitability, booking types, and purchasing behaviour to support strategic business decisions.

The objective was to identify the company's highest-value customers, understand revenue trends, evaluate customer types, and improve customer relationship management through interactive visualisations.

---

## Business Problem

Logistics companies serve hundreds of customers with varying revenue contributions and service requirements. Without effective analysis, management may struggle to:

- Identify the most valuable customers.
- Understand which customer types generate the highest profit.
- Monitor customer purchasing behaviour.
- Allocate sales resources effectively.
- Develop strategies for customer retention and revenue growth.

This dashboard addresses these challenges by transforming raw operational data into meaningful business insights.

---

## Project Objectives

- Calculate key business KPIs.
- Identify the Top 15 revenue-generating customers.
- Compare profitability across customer types.
- Analyse purchase frequency.
- Evaluate total loads by customer type.
- Build an interactive dashboard using slicers.

---

## Dataset

The dataset contains customer information including:

- Customer ID
- Customer Name
- Booking Type
- Customer Type
- Revenue
- Cost
- Profit
- Number of Loads
- Booking Date
- Account Status

---

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Interactive Dashboard Design

---

## Data Cleaning

The following data quality checks were performed:

- Checked for missing values.
- Verified data types.
- Removed duplicate records.
- Standardised customer names.
- Verified relationships between tables.
- Ensured date fields were correctly formatted.

---

## DAX Measures Created

### Total Revenue

```DAX
Total Revenue = SUM(Orders[Revenue])
```

### Total Customers

```DAX
Total Customers =
DISTINCTCOUNT(Customers[customer_id])
```

### Average Revenue

```DAX
Average Revenue =
DIVIDE([Total Revenue],[Total Customers])
```

### Profit

```DAX
Profit =
SUM(Orders[Revenue])-SUM(Orders[Cost])
```

---

## Dashboard KPIs

| KPI | Value |
|------|-------|
| Total Revenue | **262.53M** |
| Total Customers | **200** |
| Average Revenue | **1.31M** |
| Total Profit | **65.63M** |

---

## Dashboard Visualisations

### Top 15 Customers by Revenue

Visual:
- Line Chart

Purpose:
- Identify the company's highest-value customers.

Business Insight:
- A small group of customers contributes a significant proportion of total revenue.
- These customers should receive priority account management.

---

### Profit by Customer Type

Visual:
- Clustered Column Chart

Customer Types:
- Contract
- Spot
- Dedicated

Business Insight:
- Contract customers generate the highest overall profit.
- Long-term contracts provide stronger profitability than Spot customers.

---

### Purchase Frequency by Top Customers

Visual:
- Pie Chart

Purpose:
- Measure customer purchasing activity.

Business Insight:
- First Group records the highest purchase frequency.
- Purchase activity is distributed across multiple strategic customers, reducing reliance on a single account.

---

### Total Loads by Customer Type

Visual:
- Line Chart

Purpose:
- Compare shipment volumes by booking type.

Business Insight:
- Contract customers account for the largest number of loads.
- Dedicated services generate fewer loads but may represent premium logistics services.

---

## Interactive Features

The dashboard includes slicers for:

- Year
- Booking Type
- Account Status

These allow users to dynamically filter the dashboard and explore customer performance across different business dimensions.

---

## Key Business Insights

- Generated over **£262.53M** in total revenue.
- Generated **£65.63M** in profit.
- Contract customers contribute the highest profit.
- Contract bookings account for the largest shipment volume.
- Revenue is concentrated among the Top 15 customers.
- Average customer revenue exceeds **£1.31M**.

---

## Business Recommendations

- Prioritise relationship management for Top 15 customers.
- Expand Contract agreements due to their higher profitability.
- Encourage Spot customers to migrate to Contract services.
- Develop customer retention programmes for high-value accounts.
- Regularly monitor customer purchase frequency to identify declining activity.

---

## Dashboard Preview

![Dashboard](Dashboard.png)

---

## Skills Demonstrated

- Power BI
- Power Query
- Data Cleaning
- Data Modelling
- DAX
- KPI Development
- Interactive Dashboard Design
- Business Intelligence
- Data Storytelling
- Customer Analytics

---

## Future Improvements

- Add customer segmentation using RFM Analysis.
- Build customer lifetime value (CLV) metrics.
- Incorporate geographical analysis.
- Add customer churn prediction.
- Develop forecasting using Power BI AI visuals.

---

## Author

**Johnson Adebiyi**

Aspiring Healthcare Data Analyst | Data Analyst | Power BI | SQL | Excel | Python

LinkedIn: *(www.linkedin.com/in/johnson-adebiyi-649ab0175)*

GitHub: *(https://github.com/AdeJohnson1/)*

---

## License

This project is for educational and portfolio purposes only.
