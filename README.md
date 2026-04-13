
# 📊 E-Commerce Data Warehouse using DBT & Snowflake

## 🚀 Project Overview

This project demonstrates an end-to-end **data warehouse pipeline** built for an e-commerce use case. It transforms raw transactional data into analytics-ready datasets using modern data engineering tools.

The pipeline follows a **medallion-style architecture (staging → transformed → analytics marts)** and implements data modeling using a **star schema design**.

---

## 🎯 Objective

To design and build a scalable data warehouse that:

* Ingests raw e-commerce data
* Transforms and cleans data using modular SQL models
* Builds fact and dimension tables for analytics
* Ensures data quality through testing and validation

---

## 🏗️ Architecture

```
Raw Data (CSV / API)
        ↓
Staging Layer (stg_tables)
        ↓
DBT Transformations
        ↓
Data Marts (Fact & Dimension Tables)
        ↓
Analytics Ready Warehouse
```

---

## 🧰 Tech Stack

* SQL
* Python (for data preparation)
* **dbt**
* **Snowflake** *(or PostgreSQL depending on setup)*
* Git & GitHub

---

## 📦 Data Model

### Dimension Tables

* `dim_customers` → Customer details
* `dim_products` → Product catalog

### Fact Table

* `fact_orders` → Order transactions with metrics like revenue, quantity, etc.

---

## 🔄 DBT Workflow

This project uses DBT to:

* Build modular SQL transformations
* Separate staging and mart layers
* Apply reusable models
* Implement data tests (NOT NULL, UNIQUE constraints)
* Generate documentation and lineage graphs

---

## 📊 Key Features

* Star schema data modeling
* Modular DBT transformations
* Data quality testing
* Scalable warehouse design
* Reusable SQL models
* Clean separation of raw vs analytics data

---

## 🧪 Data Quality Checks

Implemented DBT tests:

* Primary key uniqueness
* Non-null constraints
* Referential integrity between fact and dimension tables

---

## 📁 Project Structure

```
DBT-Data-Warehouse-Project/
│
├── models/
│   ├── staging/
│   ├── marts/
│
├── analyses/
├── macros/
├── seeds/
├── dbt_project.yml
├── README.md
```

---

## 📈 What I Learned

* Designing a modern data warehouse
* Building transformations using DBT
* Creating star schema models
* Writing optimized SQL for analytics
* Structuring scalable data pipelines

---

## 🚀 Future Improvements

* Add Airflow orchestration
* Deploy on AWS
* Add CI/CD for DBT runs
* Integrate real-time streaming data

---

## 📌 Author

Built as part of a data engineering learning journey focused on modern cloud-based data pipelines.

---

## 💡 Note

This project simulates real-world data warehouse architecture used in modern analytics platforms.

---
