# 🛡️ TrustGuard – Automated Data Quality Pipeline using Databricks

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![PySpark](https://img.shields.io/badge/PySpark-Data%20Engineering-orange.svg)
![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-red.svg)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-Storage-green.svg)
![SQL](https://img.shields.io/badge/SQL-SparkSQL-yellow.svg)

---

# 📌 Project Overview

**TrustGuard** is an end-to-end **Data Quality Pipeline** built using **Databricks, PySpark, Delta Lake, and Spark SQL**.

The objective of this project is to automate the detection, cleaning, validation, and monitoring of retail transaction data before it is used for business analytics.

The pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** and demonstrates how real-world data engineering pipelines ensure high-quality, reliable data.

---

# 🚀 Problem Statement

Retail organizations receive transactional data from multiple source systems such as POS terminals, websites, and mobile applications.

This data often contains:

- Missing values
- Duplicate transactions
- Incorrect calculations
- Inconsistent formats
- Invalid customer information
- Referential integrity issues
- Outliers and anomalies

Poor-quality data leads to:

- Incorrect revenue reports
- Wrong inventory planning
- Duplicate customers
- Reduced marketing efficiency
- Increased manual effort
- Poor business decisions

TrustGuard solves these problems by automatically validating and cleaning incoming data.

---

# 🏗️ System Architecture

```
                 Retail CSV Files
                        │
                        ▼
               Bronze Layer (Raw)
                        │
                        ▼
          Data Quality Validation
                        │
                        ▼
            Silver Layer (Cleaned)
                        │
                        ▼
         Business Transformations
                        │
                        ▼
              Gold Layer (Reports)
                        │
                        ▼
      SQL Analytics & Business Insights
                        │
                        ▼
      DQ Report + Pipeline Monitoring
```

---

# 🥉 Bronze Layer

The Bronze layer stores the raw data exactly as received.

No transformations are performed.

Tables:

- bronze_transactions
- bronze_customers

Purpose:

- Preserve original data
- Support reprocessing
- Data lineage
- Source auditing

---

# 🥈 Silver Layer

The Silver layer performs all data cleaning and validation.

Cleaning Rules:

### Missing Values

- Replace NULL emails
- Replace NULL loyalty tiers
- Replace NULL discount values with False

### Duplicate Removal

- Remove duplicate Transaction IDs

### Standardization

- Normalize payment methods
- Standardize gender values
- Correct city names
- Convert active status values

### Validation

- Remove negative quantities
- Remove invalid prices
- Recalculate Total_Spent
- Validate Customer IDs

Tables:

- silver_transactions
- silver_customers
- rejected_records

---

# 🥇 Gold Layer

Business-ready tables for analytics.

Tables:

- final_transactions
- customer_summary
- city_sales_report
- payment_summary
- category_summary
- monthly_sales_report

These tables are optimized for reporting and dashboards.

---

# 📂 Project Structure

```
TrustGuard/
│
├── notebooks/
│   │
│   ├── bronze
│   │   ├── 01_Data_Ingestion
│   │   └── 02_Create_Customers
│   │   
│   ├── silver
│   │   ├── 03_Data_Quality_Checks
│   │   └── 04_Data_Cleaning
│   │    
│   ├── gold
│   │   └── 05_Final_Layer
│   │   
│   └── analytics
│       ├── 06_SQL_Analysis
│       ├── 07_Anomaly_Detection
│       ├── 08_DQ_Report
│       └── 09_Pipeline_Log  
│
├── data/
│   ├── raw
│   ├── bronze
│   ├── silver
│   └── final
│  
├── report/    
│
└── README.md 
```

---

# 📊 Dataset

Source:

Retail Store Sales Dataset

Rows:

Approximately 13,000 Transactions

Columns:

- Transaction_ID
- Customer_ID
- Category
- Item
- Price_Per_Unit
- Quantity
- Total_Spent
- Payment_Method
- Location
- Transaction_Date
- Discount_Applied

Customer data is generated dynamically using the Customer_ID values present in the transaction dataset.

---

# 🔍 Data Quality Checks

The pipeline performs:

### Completeness

- Missing values
- Null percentage

### Uniqueness

- Duplicate Transaction IDs
- Duplicate Customer IDs

### Consistency

- Total_Spent = Quantity × Price

### Range Validation

- Quantity > 0
- Price > 0

### Referential Integrity

- Every transaction must have a valid customer

### Format Validation

- Email
- Phone Number
- Gender
- City

---

# 🧹 Data Cleaning

Implemented transformations:

✔ Remove duplicate transactions

✔ Replace missing emails

✔ Replace missing loyalty tier

✔ Normalize payment methods

✔ Standardize gender values

✔ Correct city spellings

✔ Fill missing Discount_Applied values

✔ Validate transaction amounts

✔ Remove invalid records

---

# 📈 Business Reports

The project generates multiple analytical reports.

### Customer Summary

- Total Orders
- Total Spend
- Average Order Value

### City Sales Report

- Revenue by City
- Orders by City

### Category Report

- Revenue by Product Category

### Payment Report

- Revenue by Payment Method

### Monthly Sales Report

- Revenue Trend
- Order Trend

---

# 📊 SQL Analysis

Business queries include:

- Total Revenue
- Total Orders
- Average Order Value
- Revenue by Category
- Revenue by Payment Method
- Top 10 Customers
- Monthly Revenue
- Daily Revenue
- Highest Value Transactions
- Discount Analysis

---

# 🚨 Anomaly Detection

The pipeline identifies unusual records such as:

- High transaction values
- Large quantities
- Invalid prices
- Invalid quantities

Detected anomalies are stored in:

```
anomaly_log
```

---

# 📋 Data Quality Report

The DQ Report contains:

- Raw Records
- Clean Records
- Rejected Records
- Duplicate Records Removed
- Missing Values Fixed
- Anomalies Detected
- Pipeline Status
- Data Quality Score

---

# 📑 Pipeline Log

Every execution creates an audit log containing:

- Run ID
- Timestamp
- Records In
- Records Out
- Records Rejected
- Status
- Error Message

Stored in:

```
pipeline_log
```

---

# 🗄️ Delta Tables Created

## Bronze Layer

- bronze_transactions
- bronze_customers

## Silver Layer

- silver_transactions
- silver_customers
- rejected_records

## Gold Layer

- final_transactions
- customer_summary
- city_sales_report
- payment_summary
- category_summary
- monthly_sales_report

## Reports

- report_top_customers
- report_payment
- report_city_sales
- report_category_sales
- report_monthly_sales
- dq_report

## Monitoring

- anomaly_log
- pipeline_log

---

# 🛠️ Technologies Used

- Databricks
- Apache Spark
- PySpark
- Spark SQL
- Delta Lake
- Python
- Git
- GitHub

---

# 💡 Skills Demonstrated

- Data Engineering
- ETL Pipeline Development
- Data Cleaning
- Data Validation
- Delta Lake
- Spark SQL
- PySpark
- Medallion Architecture
- Data Quality Framework
- Data Profiling
- Business Reporting
- Pipeline Monitoring

---

# 🚀 Future Improvements

- Azure Data Factory Integration
- Databricks Workflows
- Power BI Dashboard
- Great Expectations Integration
- ML-based Anomaly Detection
- Real-time Streaming Pipeline
- CI/CD using GitHub Actions


---

# 👨‍💻 Author

**Tarun Chauhan**
B.Tech Computer Science
Poornima University

GitHub:
https://github.com/Tarunchauhan111

LinkedIn:
https://www.linkedin.com/in/tarun-chauhan-157bab298/

---