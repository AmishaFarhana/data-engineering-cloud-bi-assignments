# Data Engineering & Cloud Business Intelligence Portfolio

> Designed dimensional data warehouses, implemented ETL pipelines in Talend, built advanced Tableau dashboards, and optimized cloud data warehouse queries in AWS Redshift and Google BigQuery.

**Author:** Amisha Farhana Shaik  
**Project Type:** Data Engineering | Cloud Data Warehousing | ETL | Business Intelligence  

---

## Project Overview

This repository consolidates coursework assignments covering the full modern data lifecycle:

- Dimensional modeling & star schema design
- Fact table grain definition & KPI modeling
- Slowly Changing Dimensions (SCD)
- ETL workflows using Talend
- Advanced Tableau analytics & dashboards
- Cloud data warehouse optimization (AWS Redshift & BigQuery)
- Query cost analysis and performance tuning

The goal was to design scalable analytics systems supporting reporting, profitability analysis, and operational intelligence.

---

# 1️⃣ Dimensional Modeling – Healthcare Data Warehouse

Designed a star schema for Central Hospital to support:

- Hospital, department, and doctor performance reporting
- Patient billing and payment analysis
- Medical account credit tracking
- Insurance claim processing duration analysis

## Business Processes Modeled

- Patient billing generation
- Patient account deposits and credit usage
- Insurance claim submission and settlement

## Fact Tables Designed

- Patient Bill Fact (one bill per patient per visit)
- Patient Account Fact (one transaction per deposit/credit usage)
- Insurance Fact (one claim submission per bill)

## Key Design Concepts

- Surrogate keys vs natural keys
- Grain clarity across multiple fact tables
- Date dimension for claim duration analysis
- Daily credit balance tracking
- Percentage of credit used vs remaining
- Derived metrics (ProcessingDurationDays)

This design supports enterprise healthcare reporting and liability monitoring.

---

# 2️⃣ Advanced Tableau Analytics

Used Adventure Works and Superstore datasets to perform:

## Cross Tables & Aggregation

- Subtotals, grand totals
- Percent-of-total (Pane Down)
- Discrete vs continuous date analysis

## Statistical Modeling

- Scatter plots with trend lines
- Correlation analysis (R² = 0.91797, p < 0.0001)
- Forecasting future sales (14-month prediction)
- Clustering analysis (2 and 3 cluster scenarios)

## Calculated Fields

- Profit Margin
- Total Average Profit Margin
- Conditional profitability classification
- String concatenation
- Date difference calculations

## Dual & Combined Axis Charts

- Sick Leave vs Vacation analysis
- Price vs Cost comparisons
- Multi-measure visualization strategies

---

# 3️⃣ Interactive Dashboard Engineering

Developed multi-dashboard environments with:

- Advanced filter actions
- Context filters (Top N logic)
- Navigation between dashboards
- Cross-data-source filtering
- Region-based dynamic filtering
- Map → Scatter → Cross-table linking

Implemented:

- Market-level filtering
- Top 10 Areas / Top 5 Products logic
- Context-aware filtering sequences

This simulates enterprise executive dashboards.

---

# 4️⃣ Cloud Data Warehousing – AWS Redshift

Provisioned an AWS Redshift cluster using tickitdb sample data.

## Query Cost Optimization

Compared:

Query 1:
```sql
select sum(qtysold)
from sales
where listid in (select listid from listing where listtime > '2008-12-26');
```
Query 2:
select sum(qtysold)
from sales
where saletime > '2008-12-26'
and listid in (select listid from listing where listtime > '2008-12-26');

## 5️⃣ Google BigQuery – Cost-Aware Analytics

### GDELT Optimization

- Optimized large-scale text query  
- Reduced scanned bytes  
- Verified execution cost before running  

### Natality Dataset Analysis

- Used `bq show` for schema inspection  
- Executed nested aggregation queries  
- Extracted maternal age statistics  
- Executed father age distribution analysis  

### Demonstrated:

- Cost-conscious cloud querying  
- Public dataset exploration  
- SQL optimization in serverless environments  

---

## 6️⃣ Data Integration Using Talend

Built end-to-end ETL pipelines using:

- `Orderline.csv`  
- `Product.csv`  

### Transformations Implemented

- Sorting & filtering by price  
- Inner joins & unmatched record handling  
- Left join integration  
- Aggregation (`OverallQuantitybyOrder`)  
- Conditional routing  
- Output to logging components  

### ETL Patterns Applied

- Schema generation  
- Join reject flows  
- Aggregation logic  
- Row-level filtering  
- Data transformation pipeline design  

---

## End-to-End Architecture
Business Requirement
↓
Dimensional Modeling
↓
ETL Pipelines (Talend)
↓
Cloud Data Warehouse (Redshift / BigQuery)
↓
BI Layer (Tableau Dashboards)
↓
Executive Decision Support


---

## Technical Skills Demonstrated

- Dimensional Modeling  
- Star Schema Design  
- Fact Table Grain Definition  
- SCD Awareness  
- ETL Development (Talend)  
- Data Cleansing & Aggregation  
- Advanced Tableau Analytics  
- Dashboard Engineering  
- Query Plan Analysis  
- Redshift Cost Optimization  
- BigQuery Cost-Aware SQL  
- Cloud Data Warehousing  
- Performance Tuning  
- KPI & Profit Modeling  

---

## Why This Project Is Important

This portfolio demonstrates:

- Full data lifecycle understanding  
- Enterprise data warehouse architecture  
- Cloud data platform experience  
- Performance-aware query design  
- BI dashboard engineering  
- Real-world profitability and operational analysis modeling  

It reflects modern data engineering and business intelligence capabilities used in finance, healthcare, retail, and enterprise analytics teams.

---

## Applications

Data Engineering | Cloud Data Warehousing | Business Intelligence | ETL Development | Analytics Engineering | Enterprise Reporting
