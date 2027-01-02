# 💳 Capital One Databricks Medallion Lakehouse

![Databricks](https://img.shields.io/badge/Compute-Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-00ADD8?style=for-the-badge)
![PySpark](https://img.shields.io/badge/Processing-PySpark%20%26%20Spark%20SQL-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Medallion%20%26%20Star%20Schema-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

An end-to-end **Data Engineering** project built on **Databricks** implementing the **Medallion Architecture (`Bronze → Silver → Gold`)** with **Delta Lake** and **Star Schema** modeling for banking and financial transaction analytics.

---

## 🏗️ Architecture Overview

```text
Raw Banking & Transaction Datasets (Transactions & Accounts)
        │
        ▼  (Ingest with audit metadata & preserve full history)
┌──────────────────────────────────────────────────────────┐
│  1. Bronze Layer (Raw Ingestion — Delta Tables)          │
│     • Raw transaction and account feeds                  │
│     • Ingestion metadata for lineage & auditability      │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼  (Schema enforcement, deduplication & DQ checks)
┌──────────────────────────────────────────────────────────┐
│  2. Silver Layer (Cleansed & Conformed — Delta Tables)   │
│     • Deduplicated, validated records                    │
│     • Null & invalid record handling                     │
│     • Conformed tables ready for analytical modeling     │
└──────────────────────────┬───────────────────────────────┘
                           │
                           ▼  (Dimensional modeling & SQL optimization)
┌──────────────────────────────────────────────────────────┐
│  3. Gold Layer (Star Schema & Analytics)                 │
│     • Business-ready Dimension & Fact tables             │
│     • Optimized for fast SQL aggregations & BI           │
└──────────────────────────────────────────────────────────┘
```

---

## ✨ Pipeline Layers

| Layer | Purpose | Key Operations |
| :--- | :--- | :--- |
| **Bronze (Raw Ingestion)** | Stores raw transaction and account datasets in Delta format with ingestion metadata. | Preserves full historical lineage for reprocessing and auditability. |
| **Silver (Cleansed & Conformed)** | Cleans, validates, and standardizes raw Bronze data for downstream use. | Schema enforcement, deduplication, null/invalid record handling, and data quality checks. |
| **Gold (Star Schema & Analytics)** | Delivers analytics-ready **Dimension** and **Fact** tables for reporting and KPI tracking. | Optimized for fast Spark SQL aggregations and downstream BI dashboards. |

---

## 🛠️ Tech Stack

- **Platform & Governance:** Databricks (Notebooks, Unity Catalog / Delta Lake)
- **Distributed Processing:** PySpark & Spark SQL
- **Language:** Python

---

## 🚀 How to Run

```bash
# 1. Clone the repository (or connect directly via Databricks Git Folders)
git clone [https://github.com/MohammadQaiyyumAnsari/](https://github.com/MohammadQaiyyumAnsari/)<your-repo-name>.git
cd <your-repo-name>
```

1. **Import Notebooks:** Import the notebooks into your **Databricks Workspace** (or connect this repository via **Databricks Git Folders**).
2. **Configure Paths:** Set the source and destination paths (e.g., **Unity Catalog Volumes** or target Delta table names).
3. **Execute Sequentially:** Run the **Bronze → Silver → Gold** notebooks in order to populate the Lakehouse tables.

*(Replace `<your-repo-name>` with your exact GitHub repository name before committing.)*

---

## 👤 Author

**Mohammad Qaiyyum Ansari**  
Senior Data Engineer | Python • SQL • PySpark • Databricks • Snowflake • dbt • AWS • Azure  
- **GitHub:** [@MohammadQaiyyumAnsari](https://github.com/MohammadQaiyyumAnsari)
- **LinkedIn:** [linkedin.com/in/mohammadqaiyyumansari](https://www.linkedin.com/in/mohammadqaiyyumansari/)
