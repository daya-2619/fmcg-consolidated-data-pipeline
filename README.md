#  FMCG (Fast-Moving Consumer Goods) Consolidated Data Pipeline

##  Overview
This project demonstrates an end-to-end data engineering pipeline built using Databricks (Free Edition) for an FMCG (Fast-Moving Consumer Goods) use case.

It covers:
- Data ingestion (full + incremental loads)
- Data transformation (dimension & fact modeling)
- Data warehousing (Delta tables)
- Data visualization (dashboard)

---

##  Project Architecture

- Data Source Layer
  - Raw CSV files
  - Full load + incremental load data

- Ingestion Layer
  - Landing → Bronze tables

- Processing Layer
  - Dimension tables (Customers, Products, Pricing)
  - Fact tables (Orders)

- Storage Layer
  - Delta Lake

- Consumption Layer
  - Denormalized table for analytics
  - Dashboard for insights
  - 
<img width="20005" height="11129" alt="project_architecture" src="https://github.com/user-attachments/assets/a6322440-e16d-4f74-90a9-47e7cb66599c" />

---

##  Project Structure

```
project-de-fmcg-atlikon/
│
├── 0_data/
│   └── 2_child_company/
│       ├── full_load/orders/landing/
│       ├── incremental_load/orders/
│       └── products/products.csv
│
├── 1_codes/
│   ├── 1_setup/
│   ├── 2_dimension_data_processing/
│   ├── 3_fact_data_processing/
│
├── 2_dashboarding/
│   ├── denormalise_table_query_fmcg.txt
│   └── fmcg_dashboard.pdf
│
└── resources/
```

---

##  Technologies Used

- Databricks (Free Edition)
- Apache Spark (PySpark)
- Delta Lake
- SQL
- Python

---

##  Data Pipeline Flow

### 1. Data Ingestion
- Raw CSV data ingestion
- Supports full and incremental loads

### 2. Data Processing

#### Dimension Tables
- Customers
- Products
- Pricing
- Date

#### Fact Table
- Orders

---

### 3. Data Modeling
- Star Schema design

---

### 4. Data Consumption
- Denormalized table for reporting
- Dashboard visualization

---

##  Dashboard Insights
- Sales trends
- Product performance
- Customer insights
- Revenue analysis

<img width="1877" height="667" alt="Screenshot 2026-04-27 154630" src="https://github.com/user-attachments/assets/23d4e2a5-9a29-4144-b082-4514bf98a754" />
<img width="1869" height="766" alt="Screenshot 2026-04-27 154647" src="https://github.com/user-attachments/assets/490bf1c2-9925-4d11-a43b-f163677ff552" />
<img width="1874" height="845" alt="Screenshot 2026-04-27 154700" src="https://github.com/user-attachments/assets/9c1d3aca-30e4-4ef4-8b9d-9eb38674cf53" />



---

##  Setup Instructions

1. Upload data to Databricks
2. Run setup notebooks
3. Process dimension data
4. Load fact data (full → incremental)
5. Execute dashboard SQL

---

##  Key Features
- End-to-end pipeline
- Incremental processing
- Scalable design
- Real-world FMCG dataset

---

##  Author
Dayamay Das
