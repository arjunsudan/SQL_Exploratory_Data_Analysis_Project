# SQL Data Analytics & Business Intelligence Project

A comprehensive collection of production-grade SQL scripts for data exploration, business analytics, and performance reporting. Built directly on top of a 3-tier Gold-layer Star Schema, these scripts execute key business evaluations including exploratory data analysis (EDA), customer segmentation, time-series trends, cumulative aggregations, and performance metrics.

This repository demonstrates practical SQL design patterns for Data Analytics and BI roles, featuring complex queries using Common Table Expressions (CTEs), Window Functions (`DENSE_RANK`, `LAG`/`LEAD`, `SUM OVER`), and aggregated reporting metrics.

---

## 🔗 Related Engineering Pipeline

Looking for the underlying SQL Server Medallion Data Warehouse (Bronze, Silver, Gold layers) and ETL architecture that powers these analytical queries? 

👉 Check out the [Data Warehouse Engineering Repository](https://github.com/arjunsudan/Data_warehouse_project_with_sql).

---

🛡️ License
This project is licensed under the MIT License. You are free to use, modify, and share this project.

🌟 About Me
Hi there! I'm Arjun Sudan, an aspiring Data Analyst passionate about transforming raw transactional data into clear, actionable business insights. I focus on exploratory data analysis, business KPI tracking, advanced SQL querying, and interactive data visualization to help organizations make data-driven decisions.

-------------------------------------------------------

## 📁 Repository Structure

```text
SQL_Exploratory_Data_Analysis_Project/
├── .gitignore                          # Excludes local OS and temporary configuration files
├── LICENSE                             # MIT Open-Source License
├── README.md                           # Project documentation & pipeline overview
│
├── datasets/                           # Source Gold-layer CSV data files (3 files)
│   ├── dim_customers.csv
│   ├── dim_products.csv
│   └── fact_sales.csv
│
└── scripts/                            # Sequential SQL analysis scripts (14 files)
    ├── 01_database_exploration.sql     # Initial schema inspection and record counts
    ├── 02_explore_dimensions.sql       # Column audits and primary key validations
    ├── 03_explore_facts.sql            # Transaction date ranges and measure distribution
    ├── 04_measures_and_metrics.sql     # Total Revenue, Total Orders, and Quantity aggregations
    ├── 05_kpi_summary.sql              # Average Order Value (AOV) and overall profit metrics
    ├── 06_time_based_analytics.sql     # Time-series breakdowns across years and quarters
    ├── 07_monthly_trends.sql           # Month-over-Month (MoM) growth using LAG/LEAD
    ├── 08_cumulative_analytics.sql     # Target progression and cumulative revenue models
    ├── 09_running_totals.sql           # Running sales aggregations via SUM() OVER()
    ├── 10_segmentation_analysis.sql    # Customer Lifetime Value (CLV) bucketing
    ├── 11_customer_segmentation.sql    # Customer ranking using DENSE_RANK()
    ├── 12_product_performance.sql      # Top-performing product categories and sales distribution
    ├── 13_advanced_analytics.sql       # Complex multi-step CTE analytics
    └── 14_reporting_views.sql          # Clean SQL views structured for reporting consumption
