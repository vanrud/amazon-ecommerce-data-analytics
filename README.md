
# Amazon E-Commerce Data Analytics

## Project Overview

An end-to-end data analytics project focused on understanding e-commerce sales performance, product contribution, customer experience, returns and delivery operations.

SQL was used for data exploration and Microsoft Power BI was used to develop interactive dashboards and business insights.

## Business Problem

How can e-commerce order data reveal opportunities to improve business performance?

### Business Objectives
- Analyze annual sales performance.
- Identify high-revenue product categories.
- Compare product revenue and customer ratings.
- Investigate reasons for returned orders.
- Analyze customer ratings by delivery type.
- Compare delivery waiting times across delivery methods.

## Dataset Overview

The project uses two primary tables:

| Table | Description |
|---|---|
| Orders | Order, product, pricing, quantity, delivery, return and rating information |
| Customers | Customer age and gender attributes |

- Order records: Approximately 113,000
- Date coverage: 2015–2020

**Data limitation:** Each CustomerID appears once in the available dataset. Repeat-purchase behaviour and customer loyalty cannot be directly measured.

## Tools & Technologies

- SQL
- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel

## Data Preparation

- Corrected data types and formatting.
- Handled missing values.
- Standardized inconsistent text values.
- Validated sales calculations.
- Created a Date table and configured data relationships.

## Key Analysis & Findings

### 1. Annual Sales Performance
Revenue remained broadly stable from 2015 to 2019, followed by a significant increase in 2020.

### 2. Category Performance
Phones and Tablet and Electronics were the largest category revenue contributors.

### 3. Product Performance
Compared individual product revenue against average customer ratings using a scatter plot.

### 4. Return Analysis
Defective items, missing items, unmet expectations, wrong items and description mismatches were among the most frequently recorded return reasons.

### 5. Customer Rating Analysis
Compared average customer ratings across delivery types.

### 6. Delivery Performance
Average waiting times:
- Express: 3.49 days
- Standard Delivery: 10 days
- Shipped from Abroad: 15 days

## Power BI Dashboards

### Main Dashboard
![Main Dashboard](powerbi/screenshots/main-dashboard.png)

### Product Dashboard
![Product Dashboard](powerbi/screenshots/product-dashboard.png)

### Individual Product Dashboard
![Individual Product Dashboard](powerbi/screenshots/individual-product-dashboard.png)

## Recommendations

- Improve product merchandising using product-level performance.
- Test targeted promotions against historical baselines.
- Investigate frequently reported product and fulfilment issues.
- Monitor delivery performance and shipping costs.
- Track measurable KPIs to evaluate improvements.

## Project Limitations

- Repeat-purchase history is unavailable.
- Observed relationships do not establish causation.
- Promised delivery timestamps and detailed logistics data are unavailable.

## Author

Durnav Pattnaik

Amazon E-Commerce Data Analytics
