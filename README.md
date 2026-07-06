# Retail Sales Forecasting

This project demonstrates how multi-year retail sales data can be transformed into interactive business dashboards using Python and Power BI. It focuses on sales performance, inventory monitoring, and forecasting through data visualization and business intelligence techniques.

---

## Project Overview

The project uses a synthetic retail dataset containing daily transactions across multiple stores and product categories. It showcases an end-to-end analytics workflow, including data preparation, KPI creation, dashboard development, and sales trend analysis.

The dataset spans **1 January 2020 to 31 December 2023** with over **730,000 transaction records**, enabling large-scale retail sales analysis.

---

## Dataset

The dataset includes:

- Transaction Date
- Store, Region, and Location
- Product and Category
- Units Sold
- Unit Price
- Revenue
- Inventory Level

> **Note:** The dataset is synthetic and created for educational and portfolio purposes. It does not represent any real company.

---

## Key Business KPIs

- Total Revenue
- Units Sold
- Average Inventory
- Service Level
- Revenue by Category
- Store Performance
- Top 10 Products
- Monthly Sales Trend

---

## Data Model

The Power BI report follows a **Star Schema** consisting of:

- Calendar Dimension
- Store Dimension
- Product Dimension
- Sales Fact Table

DAX measures were created to calculate KPIs, ratios, and dynamic metrics for interactive reporting.

---

## Dashboard Insights

### Monthly Revenue Trend

![Monthly Revenue Trend](dashboard_sales_trend.png)

---

### Top 10 Products by Revenue

![Top Products](dashboard_top_products.png)

---

### Store Performance (Revenue vs Inventory)

![Store Performance](dashboard_store_scatter.png)

---

### Revenue by Product Category

![Category Revenue](dashboard_category_revenue.png)

---

### Service Level Trend

![Service Level Trend](dashboard_service_level_trend.png)

---

## Key Insights

- Identified seasonal sales patterns across four years.
- Compared revenue performance across stores and product categories.
- Analyzed inventory levels alongside sales performance.
- Evaluated Top 10 revenue-generating products.
- Monitored service-level trends to understand stock availability.

---

## Tools & Technologies

- **Python** (Pandas, NumPy, Matplotlib)
- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Git & GitHub**

---

## Features

- Interactive Power BI Dashboard
- Drill-down Analysis
- Dynamic Slicers
- KPI Cards
- Revenue & Inventory Analysis
- Product & Store Performance Analysis
- Sales Trend Visualization

---

## Repository Structure

```
.
├── dashboard_category_revenue.png
├── dashboard_sales_trend.png
├── dashboard_service_level_trend.png
├── dashboard_store_scatter.png
├── dashboard_top_products.png
├── etl.py
├── sales_monthly.csv
├── category_monthly.csv
├── product_monthly.csv
├── weekly_sales.csv
├── findings.md
├── findings.html
├── requirements.txt
└── README.md
```

---

## Project Purpose

This project was developed as a portfolio project to demonstrate practical skills in retail sales analytics, dashboard development, KPI reporting, and business intelligence using Python and Power BI.
