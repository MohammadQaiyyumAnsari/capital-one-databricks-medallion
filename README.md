# Capital One Databricks Medallion Lakehouse

An end-to-end **Data Engineering** project built on **Databricks** implementing the **Medallion Architecture (Bronze → Silver → Gold)** with **Delta Lake** and **Star Schema** modeling for banking and financial transaction analytics.

## Architecture Overview

1. **Bronze Layer (Raw Ingestion)**
   - Ingests raw transaction and account datasets into Delta tables with ingestion metadata.
   - Preserves full historical lineage for reprocessing and auditability.

2. **Silver Layer (Cleansed & Conformed)**
   - Performs schema enforcement, deduplication, and null/invalid record handling.
   - Applies data quality checks and prepares conformed tables for analytics.

3. **Gold Layer (Star Schema & Analytics)**
   - Builds business-ready Dimension and Fact tables for reporting and KPI tracking.
   - Optimized for fast SQL aggregations and downstream BI dashboards.

## Tech Stack
- **Databricks** (Notebooks, Unity Catalog / Delta Lake)
- **PySpark & Spark SQL**
- **Python**

## How to Run
1. Import the notebooks into your Databricks Workspace (or connect this repository via Databricks Git Folders).
2. Configure the source/destination paths (e.g., Unity Catalog Volumes or table names).
3. Run the Bronze → Silver → Gold notebooks sequentially to populate the Lakehouse tables.
