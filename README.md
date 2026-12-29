# 🚆 UK Train Rides Analytics Dashboard

An end-to-end data analysis project covering data cleaning, modelling, SQL, and interactive dashboards using Power BI, analysing UK train ride transactions to uncover insights about sales performance, customer behaviour, delays, and operational efficiency.

## 1. The Problem

A train operator needed to understand its business beyond total ticket sales: which routes and ticket types were performing, where delays and cancellations were happening, and how customers were buying — so it could improve both revenue and service.

## 2. Defining Everything

### The Data

UK train ride transactions, covering routes, stations, ticket types, payment methods, pricing, delays, and cancellations.

### Business Questions

- How are sales and revenue performing overall, and by route, ticket type, and purchase channel?
- Which routes are the most active, and which have the highest delays?
- How do delays and cancellations vary over time and across stations?
- How do customers behave — purchase patterns, railcard usage, and price differences across segments?
- What is the impact of discounts and purchase channels on revenue?

### Tools & Technologies

- **Power BI** — Interactive dashboards
- **Power Query** — Data cleaning and transformation
- **SQL** — Database structure, relationships, and data preparation
- **DAX** — Measures and KPIs
- **Excel** — Data source

## 3. The Solution

### Step 1. Clean the Data

Prepared the raw train ride transactions for analysis.

### Step 2. Model the Data

Designed the ERD and schema mapping, translating entities such as transactions, stations, ticket types, and payment methods into tables with primary and foreign keys.

![ERD](erd.png)

The ERD represents the overall structure of the database, showing the relationships between key entities such as transactions, stations, ticket types, and payment methods.

![Schema](schema.png)

The schema mapping translates the ERD into actual database tables with defined primary and foreign keys, ensuring data integrity and efficient joins across tables.

### Step 3. Prepare with SQL

Created the database structure, defined relationships, and prepared clean, structured datasets for analysis.

![SQL](sql.png)

SQL was used to create the database structure, define relationships, and perform data extraction and transformation.

![Table](table.png)

A sample of the dataset after cleaning and transformation, including key fields such as route, ticket type, payment method, and pricing.

### Step 4. Build the Dashboards

Developed Power BI dashboards for performance, sales, routes, operations, and customers.

#### Performance Overview

![Performance](performance.png)

A high-level overview of business performance, including total revenue, total trips, delay rate, and refunds — for monitoring overall system efficiency and key performance indicators.

#### Sales Analysis

![Sales](sales.png)

Revenue performance, including total sales, average ticket price, and the impact of discounts and purchase channels on revenue.

#### Route Analysis

![Route](route.png)

Route performance — the most active routes, revenue distribution, and routes with high delays or operational issues.

#### Operational Analysis

![Operational](operational.png)

Operational efficiency, including delay rate, cancellation rate, and delay patterns across time and stations.

#### Customer Insights

![Customer](customer.png)

Customer behaviour, including purchase patterns, railcard usage, and variations in pricing across customer segments.

## 4. Key Results / Insights

- A complete workflow from raw transactions to dashboards: cleaning, ERD and schema design, SQL preparation, and Power BI reporting
- One place to monitor revenue, trips, delays, refunds, and cancellations
- Route, sales, and customer views that show where performance is strong and where operations need attention

## 5. Repository Structure

```text
README.md
erd.png            # Entity Relationship Diagram
schema.png         # Schema mapping
sql.png            # SQL implementation
table.png          # Data preview after cleaning
performance.png    # Performance Overview dashboard
sales.png          # Sales Analysis dashboard
route.png          # Route Analysis dashboard
operational.png    # Operational Analysis dashboard
customer.png       # Customer Insights dashboard
```

> This repository contains the dashboard screenshots and the data modelling diagrams. The Power BI file and source dataset are not included here.

## 6. How to View

Browse the dashboard screenshots above — each image corresponds to one dashboard page: Performance Overview, Sales Analysis, Route Analysis, Operational Analysis, and Customer Insights.

---

## Author

**Mohamed Helal** — Data Analyst, Cairo, Egypt

- Portfolio: https://mohmaednasser.github.io/
- LinkedIn: https://www.linkedin.com/in/mohamed-helal-data
- Email: nasserhelal34@gmail.com
