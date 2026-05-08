# SQL Data Warehouse Project

## Overview

This project demonstrates the development of a modern SQL Data Warehouse using Microsoft SQL Server. The warehouse follows the Medallion Architecture approach using Bronze, Silver, and Gold layers to organize and transform data systematically.

The project covers:

* Data ingestion from CSV files
* ETL pipeline development using Stored Procedures
* Data cleaning and transformation
* Dimensional modeling
* Star schema creation
* Data quality validation
* Analytical query preparation

The project simulates a real-world data engineering workflow used in enterprise analytics systems.

# Data Source
 
 - https://github.com/DataWithBaraa/sql-data-warehouse-project/tree/main/datasets

---

# Architecture

The warehouse is designed using a three-layer architecture:

```text
Source CSV Files
        ↓
Bronze Layer (Raw Data)
        ↓
Silver Layer (Cleaned & Transformed Data)
        ↓
Gold Layer (Business-Ready Analytical Model)
```

---

# Technologies Used

| Technology                          | Purpose                                 |
| ----------------------------------- | --------------------------------------- |
| Microsoft SQL Server                | Database Management System              |
| SQL Server Management Studio (SSMS) | Query execution and management          |
| T-SQL                               | Data transformation and warehouse logic |
| CSV Files                           | Source data                             |

---

# Database Setup

## Create Database

The project begins by creating the main warehouse database:

```sql
CREATE DATABASE DataWarehouse;
```

Schemas are then created for each warehouse layer:

```sql
CREATE SCHEMA bronze;
CREATE SCHEMA silver;
CREATE SCHEMA gold;
```

---

# Bronze Layer

## Purpose

The Bronze Layer stores raw data exactly as received from source systems.

Characteristics:

* Raw ingestion layer
* Minimal transformation
* Stores original source data
* Used for traceability and auditing

---

## Bronze Tables

The following tables were created:

### CRM Tables

* bronze.crm_cust_info
* bronze.crm_prd_info
* bronze.crm_sales_details

### ERP Tables

* bronze.erp_loc_a101
* bronze.erp_cust_az12
* bronze.erp_px_cat_g1v2

---

## Data Loading Process

Data is loaded into Bronze tables using:

```sql
BULK INSERT
```

A stored procedure was created:

```sql
bronze.load_bronze
```

This procedure:

* Truncates existing Bronze tables
* Loads CSV files into SQL Server
* Logs execution duration
* Handles errors using TRY/CATCH blocks

---

# Silver Layer

## Purpose

The Silver Layer performs data cleaning and transformation.

Characteristics:

* Cleans invalid records
* Standardizes data
* Removes duplicates
* Handles null values
* Applies business rules

---

## Silver Tables

The following cleaned tables were created:

* silver.crm_cust_info
* silver.crm_prd_info
* silver.crm_sales_details
* silver.erp_loc_a101
* silver.erp_cust_az12
* silver.erp_px_cat_g1v2

---

## Key Transformations

Examples of transformations implemented:

| Transformation   | Purpose                   |
| ---------------- | ------------------------- |
| TRIM()           | Remove extra spaces       |
| CASE statements  | Standardize values        |
| NULL handling    | Improve consistency       |
| Date conversions | Standardize formats       |
| Deduplication    | Prevent duplicate records |

---

## Silver ETL Procedure

A stored procedure was created:

```sql
silver.load_silver
```

Responsibilities:

* Extract data from Bronze layer
* Clean and transform records
* Insert standardized data into Silver tables
* Apply business logic

---

# Gold Layer

## Purpose

The Gold Layer contains business-ready analytical views.

Characteristics:

* Optimized for reporting and analytics
* Implements dimensional modeling
* Uses Star Schema architecture
* Supports BI dashboards and KPIs

---

# Star Schema Design

The Gold Layer consists of:

## Dimension Tables

### gold.dim_customers

Contains:

* Customer information
* Demographics
* Country
* Gender
* Marital status

### gold.dim_products

Contains:

* Product details
* Category information
* Product hierarchy
* Product line

---

## Fact Table

### gold.fact_sales

Contains:

* Sales transactions
* Order details
* Sales amount
* Quantity
* Product relationships
* Customer relationships

---

# Surrogate Keys

Surrogate keys were generated using:

```sql
ROW_NUMBER()
```

Purpose:

* Create warehouse-specific unique identifiers
* Improve dimensional modeling
* Maintain stable relationships

Examples:

* customer_key
* product_key

---

# Data Quality Checks

Data validation scripts were implemented to ensure warehouse integrity.

## Validation Performed

### 1. Duplicate Key Checks

Ensures:

* customer_key is unique
* product_key is unique

### 2. Referential Integrity Checks

Ensures:

* Every sales record references a valid customer
* Every sales record references a valid product

---

# ETL Workflow

The complete ETL workflow follows this sequence:

```text
1. Load Bronze Layer
2. Validate Bronze Data
3. Load Silver Layer
4. Validate Silver Data
5. Create Gold Views
6. Run Gold Quality Checks
7. Perform Analytics Queries
```

---

# Analytical Capabilities

The warehouse supports business analysis such as:

* Total sales analysis
* Sales by country
* Customer segmentation
* Product performance analysis
* Sales trend reporting
* KPI generation

---

# Sample Analytical Query

```sql
SELECT
    dc.country,
    SUM(fs.sales_amount) AS total_sales
FROM gold.fact_sales fs
LEFT JOIN gold.dim_customers dc
    ON fs.customer_key = dc.customer_key
GROUP BY dc.country
ORDER BY total_sales DESC;
```

---

# Key Concepts Learned

This project demonstrates practical implementation of:

| Concept                | Description                      |
| ---------------------- | -------------------------------- |
| ETL Pipelines          | Extract, Transform, Load process |
| Data Warehousing       | Centralized analytical storage   |
| Medallion Architecture | Bronze, Silver, Gold layering    |
| Dimensional Modeling   | Fact and Dimension design        |
| Star Schema            | Analytical data modeling         |
| Stored Procedures      | ETL automation                   |
| Data Validation        | Quality assurance checks         |
| Referential Integrity  | Relationship consistency         |
| SQL Transformations    | Data cleaning and enrichment     |

---

# Future Improvements

Potential enhancements:

* Add indexes for performance optimization
* Integrate Power BI dashboards
* Automate scheduling using SQL Server Agent
* Add incremental loading
* Implement Slowly Changing Dimensions (SCD)
* Add monitoring and logging framework

---

# Project Outcome

This project successfully demonstrates the development of a complete SQL-based Data Warehouse pipeline using Microsoft SQL Server.

The solution provides:

* Structured data organization
* Clean and reliable analytical data
* Scalable warehouse architecture
* Business-ready reporting layer

The project reflects core concepts used in modern data engineering and business intelligence systems.

---

