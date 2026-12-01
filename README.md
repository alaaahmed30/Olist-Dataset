# Olist E-Commerce Analytics – Power BI Dashboards

A four-page, interactive Power BI report built on the Olist Brazilian e-commerce dataset (~100K orders, 2016–2018). It turns raw order, customer, seller, product, payment, review and geolocation data into a view of sales, marketing and operations performance.

## Dashboards

| Page | Audience | Focus |
|---|---|---|
| **Executive** | Leadership | Revenue, YoY growth, orders, customers, retention, review distribution, top sellers and categories |
| **Sales** | Sales / Category managers | Revenue trend, units sold, order value, price vs. volume by category |
| **Marketing** | Marketing / CRM | Customer base, repeat behavior, order trends, demand by category, revenue by city |
| **Operations** | Logistics | Delivery time, late deliveries, freight cost by city and category |

## Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | 13.59M |
| Revenue Growth (YoY) | [X]% ([year] vs. [previous year]) |
| Total Orders | 99K |
| Total Customers | 96K |
| Repeat Customers | 3K |
| Repeat Purchase Rate | 3% |
| Units Sold | 113K |
| Average Order Value | 137.75 |
| Average Selling Price | 120.65 |
| Revenue per Customer | 141.44 |
| Late Delivery Rate | 8% |
| Average Delivery Time | 12.5 days |
| Total Freight Value | 2.25M |

## What Each Page Shows

### 1. Executive Dashboard
- KPI cards: revenue, YoY growth, orders, customers, repeat customers, repeat purchase rate
- Orders by review score
- Top sellers by total orders
- Category table with total revenue and YoY growth
- Revenue growth vs. total revenue by category

### 2. Sales Dashboard
- KPI cards: revenue, YoY growth, orders, units sold, average order value, average selling price
- Revenue trend by year
- Total revenue by product category
- Average selling price vs. units sold vs. revenue by category

### 3. Marketing Dashboard
- KPI cards: customers, repeat customers, repeat purchase rate, revenue per customer, AOV, orders
- Orders over time
- Orders by product category
- Map of revenue by customer city

### 4. Operations Dashboard
- KPI cards: orders, delivered orders, late delivery rate, average delivery time, total freight value
- Average delivery time by month
- Late delivery rate and average delivery time by city
- Freight cost by product category

## Interactivity
- Slicers on every page: product category, city, review score, payment type
- Navigation buttons between pages
- Consistent dark-navy and lime theme across all pages

## Tools & Techniques
- **Power BI** – report design, visuals, slicers, navigation
- **Power Query** – data cleaning and transformation
- **DAX** – measures for revenue, YoY growth, AOV, repeat purchase rate, late delivery rate, delivery time
- **Data modeling** – relational model across orders, order items, customers, sellers, products, payments, reviews and geolocation, with a dedicated date table

## DAX Highlights

YoY growth is calculated against the same period in the previous year using a date table:

```dax
Previous Year Revenue =
CALCULATE([Total Revenue], DATEADD(DateTable[Date], -1, YEAR))

Revenue Growth (YOY) =
DIVIDE([Total Revenue], [Previous Year Revenue]) - 1
```

> Note: 2016 and 2018 are partial years in the dataset, so YoY is only meaningful when a single year is selected.

## Key Findings
- Revenue is concentrated in a few categories, led by health & beauty, watches & gifts, and bed/bath/table.
- Only about 3% of customers made a repeat purchase, so most revenue comes from one-time buyers. Retention is the biggest growth opportunity.
- Average delivery time is about 12.5 days and about 8% of orders arrive late.
- [Add one finding from your fixed YoY or monthly view, e.g. growth in the last full year.]

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle).

