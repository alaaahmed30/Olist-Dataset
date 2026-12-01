Olist E-Commerce Analytics – Power BI Dashboards

A four-page, interactive Power BI report built on the Olist Brazilian e-commerce dataset. It turns raw order, customer, seller, product, payment, review and geolocation data into a decision-ready view of sales, marketing and operations performance.

Dashboards
Page	Audience	Focus
Executive	Leadership	Top-line health: revenue, growth, orders, customers, retention, review distribution, seller and category performance
Sales	Sales / Category managers	Revenue trend over time, units sold, order value, pricing vs. volume by category
Marketing	Marketing / CRM	Customer base, repeat behavior, seasonality, demand by category, geographic revenue
Operations	Logistics	Delivery speed, late deliveries, freight cost by city and category
Key Metrics
Metric	Value
Total Revenue	13.59M
Revenue Growth (YoY)	1.19
Total Orders	99K
Total Customers	96K
Repeat Customers	3K
Repeat Purchase Rate	0.03
Units Sold	113K
Average Order Value	137.75
Average Selling Price	120.65
Revenue per Customer	141.44
Late Delivery Rate	0.08
Average Delivery Time	12.50 days
Total Freight Value	2.25M
What Each Page Shows
1. Executive Dashboard
KPI cards: revenue, YoY growth, orders, customers, repeat customers, repeat purchase rate
Order count by review score
Total orders by seller
Category table with total revenue and YoY growth
Bubble chart: revenue growth vs. total revenue vs. orders by category
2. Sales Dashboard
KPI cards: revenue, YoY growth, orders, units sold, average order value, average selling price
Revenue YTD by year (2016–2018)
Total revenue by product category
Scatter: average selling price vs. units sold vs. revenue by category
3. Marketing Dashboard
KPI cards: customers, repeat customers, repeat purchase rate, revenue per customer, AOV, orders
Total orders by month (seasonality)
Total orders by product category
Map of total revenue by customer city
4. Operations Dashboard
KPI cards: orders, delivered orders, late delivery rate, average delivery time, total freight value
Average delivery time by month
Late delivery rate and average delivery time by city
Total freight by product category
Interactivity
Slicers on every page: product category, city, review score, payment type
Page navigation buttons (arrows) between dashboards
Consistent dark-navy and lime visual theme across pages
Tools & Techniques
Power BI – report design, visuals, slicers, navigation
Power Query – data cleaning and transformation
DAX – measures for revenue, YoY growth, AOV, repeat purchase rate, late delivery rate, delivery time
Data modeling – star-schema style relationships across orders, order items, customers, sellers, products, payments, reviews and geolocation
T-SQL / Excel – data preparation and validation (edit to match what you actually used)
Dataset

Brazilian E-Commerce Public Dataset by Olist (Kaggle), covering roughly 100K orders from 2016 to 2018.

Insights Observed
Revenue is concentrated in a few categories led by health & beauty, watches & gifts, and bed/bath/table.
Repeat purchase rate is only about 3%, so almost all revenue comes from one-time buyers. Retention is the biggest growth lever.
Order volume drops sharply after August, then partially recovers in November.
Average delivery time is about 12.5 days and peaks in the early months of the year; about 8% of orders arrive late.
