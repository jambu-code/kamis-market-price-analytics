# Kenya Agricultural Market Information System (KAMIS) — Market Price Pipeline & Analytics (v1.0)

## 🎯 Problem Statement

Many farmers in Kenya sell their produce immediately after harvest at low farm-gate prices or rely on middlemen due to limited visibility into broader market price trends, preventing them from maximizing profits. While historical price records exist on the Ministry of Agriculture's KAMIS portal (`kamis.kilimo.go.ke`), the raw data is fragmented across individual product pages, inconsistently formatted, and cluttered with duplicate entries. Without a structured data pipeline and clear visual analytics, farmers and agricultural stakeholders cannot easily compare multi-year price trends or identify the peak months of the year to strategically time their sales for maximum returns.

---

## 📌 Project Objectives (Version 1.0 Scope)

The primary objective of Version 1.0 is to build a reproducible end-to-end data pipeline that extracts, cleans, models, and visualizes multi-year agricultural commodity price trends so farmers and stakeholders can identify peak selling months:

1. **Automated Data Acquisition:** Extract historical market records across **20 agricultural commodities** from `kamis.kilimo.go.ke` using defensive Python web scraping (`290,866 raw rows × 11 columns`).
2. **Data Standardization & Deduplication:** Clean malformed price strings, standardize date formats, prune non-essential columns, and remove duplicate records using `pandas` to produce a reliable analytical dataset (`278,312 clean rows × 9 columns`).
3. **Relational Data Modeling:** Ingest the cleaned data into a local **MySQL** database (`kamis_db`) directly from **Anaconda Jupyter Notebook** (`SQLAlchemy`, `PyMySQL`, `JupySQL`) and normalize it into a Star Schema (Fact and Dimension tables) optimized for analytical querying.
4. **National Price Trend Visualization (MVP):** Connect **Power BI Desktop** to MySQL to deliver an interactive dashboard featuring:
   * A **Wholesale Price Trend** line chart comparing national monthly averages across **2024**, **2025**, and **2026 (through November)** to highlight seasonal price peaks.
   * A **Retail Price Trend** line chart comparing national monthly averages across **2024**, **2025**, and **2026 (through November)**.
   * An interactive **20-Commodity Slicer** enabling dynamic filtering across any tracked crop.

---

## 🏗️ End-to-End Architecture

```text
[KAMIS Web Portal (kamis.kilimo.go.ke)]
       │  Python (requests + BeautifulSoup4 + time.sleep)
       ▼
[Raw CSV Exports (290,866 rows × 11 cols)] ──► Incremental per-product ID backups
       │  Python (pandas: column pruning, string/date cleaning, drop_duplicates)
       ▼
[Cleaned Staging Dataset (278,312 rows × 9 cols)]
       │  Python → MySQL Bridge (SQLAlchemy + PyMySQL + JupySQL %sql/%%sql)
       ▼
[MySQL Database (kamis_db)] ──► Normalized Star Schema (Fact & Dimension Tables)
       │
       ▼
[Power BI Desktop (v1.0 MVP)] ──► Wholesale & Retail Line Visuals + 20-Crop Slicer
```

---

## 🛠️ Explicit Tech Stack & Libraries

* **Environment:** Anaconda Navigator & Jupyter Notebook
* **Web Scraping & HTTP Requests:** Python (`requests`, `BeautifulSoup` / `bs4`, `time`, `random`)
* **Data Cleaning & Transformation:** Python (`pandas`, `numpy`)
* **Database Engine:** MySQL Server (`kamis_db`)
* **Jupyter-to-MySQL Integration & Querying:**
  * `SQLAlchemy` & `PyMySQL` (connecting Jupyter Notebook to MySQL via `mysql+pymysql://`)
  * `JupySQL` (`%sql` and `%%sql` magic commands for running SQL queries and normalization commands directly inside Jupyter Notebook cells)
  * `sqlalchemy.text` (programmatic execution of SQL statements)
* **Data Visualization:** Power BI Desktop (DAX measures & interactive visuals)

---

## 🧹 Data Cleaning & Volume Summary

| Pipeline Stage | Dimensions (Rows × Columns) | Key Operations Performed |
| --- | --- | --- |
| **Raw Extracted Data** | **290,866 rows × 11 columns** | Scraped historical entries across 20 commodity IDs using randomized 4–8 second `time.sleep` delays and incremental per-ID CSV checkpoints. |
| **Cleaned & Deduplicated Data** | **278,312 rows × 9 columns** | Dropped 2 non-essential/redundant columns, stripped whitespace and formatting artifacts, cast price values to numeric floats, standardized date fields, handled missing entries, and ran `drop_duplicates()` (removing 12,554 duplicate rows) while retaining separate pre- and post-deduplication backups. |

---

## 🗄️ Database Modeling Workflow (`kamis_db`)

Using `SQLAlchemy`, `PyMySQL`, and `JupySQL` (`%sql` / `%%sql`) inside Jupyter Notebook, the cleaned staging table was transformed into a **Star Schema** to eliminate text redundancy and accelerate Power BI DAX aggregations:

* **Staging Ingestion:** Loaded the deduplicated DataFrame (`278,312 rows × 9 cols`) into MySQL as a raw staging table via `df.to_sql()`.
* **Dimension Tables (Lookup Entities):** Extracted distinct attributes with auto-incrementing surrogate primary keys:
  * `dim_commodity` — Unique tracked crops, varieties, and grading classifications.
  * `dim_market` — Market names, counties, and regional classifications across Kenya.
  * `dim_date` — Calendar attributes (full date, year, month number, month name, quarter) for time-series slicing.
* **Fact Table (`fact_market_prices`):** Stores transactional price metrics (**Wholesale Price**, **Retail Price**, and **Supply Volume**) linked to dimension tables via indexed foreign keys (`commodity_id`, `market_id`, `date_id`).

---

## 📁 Repository Structure

```text
kamis-market-price-analytics/
│
├── data/
│   ├── raw/                     # Incremental per-product ID CSV scrapes (290,866 rows)
│   └── processed/               # Pre- and post-deduplication clean CSV backups (278,312 rows)
│
├── notebooks/
│   ├── 01_kamis_web_scraper.ipynb        # Defensive scraping script (requests + BeautifulSoup4)
│   ├── 02_data_cleaning_dedup.ipynb      # Pandas cleaning, standardization & deduplication
│   └── 03_mysql_star_schema_etl.ipynb    # SQLAlchemy + JupySQL ingestion & Star Schema SQL
│
├── sql/
│   └── star_schema_ddl.sql               # Standalone MySQL DDL & indexing scripts
│
├── powerbi/
│   └── kamis_price_trends_v1.pbix        # Power BI Desktop v1.0 MVP dashboard file
│
├── requirements.txt                      # Python dependencies
└── README.md                             # Project documentation
```

---

## 🚀 Future Upgrades to v2.0

Planned enhancements for the next release include:

1. **County & Regional Drill-Downs:** Expand Power BI visuals to compare regional price disparities and county-level wholesale-to-retail spreads across Kenya.
2. **Automated Scheduled Refresh:** Orchestrate incremental daily/weekly scraping and MySQL upserts using **Apache Airflow** or **GitHub Actions** instead of manual notebook runs.
3. **Full Commodity Coverage:** Scale extraction from the initial 20 staple crops to all tracked livestock, horticultural, and grain commodities on `kamis.kilimo.go.ke`.
4. **Seasonality & Price Forecasting:** Integrate **Prophet** or **SARIMA** time-series models in Python to forecast seasonal price spikes and write predictions back to MySQL for dashboard visualization.
