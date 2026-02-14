# Databricks-Medallion-Pipeline
End-to-end Databricks data pipeline implementing Medallion Architecture (Bronze/Silver/Gold) to process Amazon S3 data using Delta Lake with incremental transformations and merge operations.

📌 Project Overview

This project demonstrates the design and implementation of an end-to-end data pipeline using Databricks, Amazon S3, and Delta Lake, following the Medallion Architecture (Bronze, Silver, Gold) pattern.

The pipeline processes raw data from cloud storage, applies transformations and data quality checks, and produces analytics-ready datasets. It also showcases incremental data processing and merge/upsert strategies for integrating datasets.

❗ Problem Statement

Raw data stored in cloud object storage often contains:

Missing values

Duplicate records

Inconsistent formats

Unvalidated schema

Such data cannot be directly used for analytics or reporting.

This project addresses the challenge by building a structured multi-layer pipeline to:

✔ Preserve raw data
✔ Improve data quality
✔ Enable reliable analytics
✔ Support incremental updates

🏗️ Architecture Design

The pipeline follows the Medallion Architecture:

#Amazon S3 → Bronze → Silver → Gold → Integration

#Bronze Layer (Raw Data)

Ingested raw files from Amazon S3
<img width="1771" height="585" alt="Screenshot 2026-02-13 221713" src="https://github.com/user-attachments/assets/cf90b408-b5c3-46cf-99d1-b2c8991e7eb8" />

Stored data without transformation
<img width="742" height="568" alt="image" src="https://github.com/user-attachments/assets/0c732e7f-9f86-42bd-b8fd-50226832ddc8" />

Maintained source-of-truth datasets

#Silver Layer (Cleaned Data)

Applied data cleansing and validation

Removed duplicates
<img width="720" height="170" alt="image" src="https://github.com/user-attachments/assets/afdff4d8-fa17-4b87-a17a-da0f65a15a4e" />

Standardized formats & Handled null values
<img width="452" height="407" alt="image" src="https://github.com/user-attachments/assets/082fa789-145e-4f99-810e-0d669f30be1d" />
<img width="737" height="508" alt="image" src="https://github.com/user-attachments/assets/80b4e61d-0b72-413a-8535-dcdbb5712711" />
<img width="721" height="610" alt="image" src="https://github.com/user-attachments/assets/3ea79645-6db8-4c11-b506-40679ebd55b1" />
Fixing missing values of "city" taking customer input
<img width="595" height="452" alt="Screenshot 2026-02-14 152115" src="https://github.com/user-attachments/assets/bfedbcf7-f5d7-4117-b59c-ce3aad2455c8" />

Cleaned Data:
<img width="865" height="605" alt="image" src="https://github.com/user-attachments/assets/f9c420b1-128a-4ed6-8bf6-e98185c28f21" />

#Gold Layer (Business-Ready Data)

Created aggregated datasets
<img width="935" height="513" alt="image" src="https://github.com/user-attachments/assets/0e0a4f6b-874a-4656-ab29-9312dc877c88" />

Generated analytics-friendly tables
<img width="810" height="257" alt="image" src="https://github.com/user-attachments/assets/0ca2fd37-ef8e-48a7-8a3e-c312b0495837" />

Prepared reporting metrics

Integration Layer

Merged processed data with parent company datasets

Implemented Delta Lake merge/upsert logic
<img width="819" height="424" alt="image" src="https://github.com/user-attachments/assets/6de8bf84-ba75-434b-b802-c8dfe9c20b2a" />

🔄 Pipeline Workflow

1️⃣ Data Ingestion
Raw data files were loaded from Amazon S3 into Databricks.

2️⃣ Bronze Processing
Data stored in Bronze Delta tables preserving raw structure.

3️⃣ Silver Transformations
Performed:

Data cleansing

Deduplication

Validation checks

Column transformations

4️⃣ Gold Aggregations
Built:

Aggregated metrics

Business-level datasets

5️⃣ Merge / Upsert Operations
Integrated datasets using Delta Lake merge operations to handle incremental updates.






