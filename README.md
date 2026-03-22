# FMCG Data Lakehouse Pipeline (Databricks)

## Overview

This repository contains an end-to-end Databricks lakehouse pipeline that simulates the integration work required after a fast-moving consumer goods (FMCG) merger. The notebooks inside `1_codes/` ingest CSV drops from both the parent and child companies (stored locally under `0_data/` and easily synced to S3/DBFS), standardize the feeds, and publish analytics-ready Delta tables.

## Problem Statement

Two FMCG companies must consolidate their operational data, but the feeds arrive with divergent schemas, inconsistent naming conventions, and varying delivery cadences (full vs incremental loads). The objective is to build a reliable, repeatable pipeline that cleans, standardizes, and persists this data in a medallion-style architecture so analytics teams can trust the resulting KPIs.

> Build a resilient pipeline to clean, standardize, and transform FMCG data into analytics-ready datasets.

## Architecture

- **Medallion layout**
  - **Bronze** – raw CSV ingestion from S3/DBFS (mirrored locally in `0_data/`).
  - **Silver** – curated dimension tables with business logic applied in PySpark.
  - **Gold** – fact tables and aggregates surfaced for BI consumers.
- **Data flow**
  ```
  AWS S3 or DBFS → Databricks Notebooks (Bronze) → Silver → Gold → BI Dashboard
  ```
- **Reference diagram**
  ![Project architecture](resources/project_architecture.png)

## Tech Stack

- Databricks Lakehouse Platform + Unity Catalog
- Apache Spark / PySpark + Delta Lake
- Amazon S3 (or any object storage) for raw drops
- SQL + Python

## Key Features

### 1. Data Ingestion

- Full and incremental CSV snapshots land under `0_data/<company>/<load_type>/` and are uploaded to object storage.
- Bronze notebooks capture lineage columns (ingestion timestamp, source file) for traceability.

### 2. Data Cleaning (Silver Layer)

Handles common quality issues:

- Standardizes schemas and column naming between parent vs child entities.
- Normalizes strings, trims whitespace, resolves casing.
- Validates business rules (no negative prices, valid IDs, legal date ranges).
- Deduplicates incoming rows using business keys and load timestamps.

### 3. Data Modeling

- Dimension notebooks (`1_codes/2_dimension_data_processing`) produce customer, product, and pricing dimensions ready for surrogate-key joins.
- Fact notebooks (`1_codes/3_fact_data_processing`) assemble order transactions with slowly changing attributes.

### 4. Incremental Processing

- Sample incremental files under `incremental_load/` enable validation of merge/upsert logic.
- Fact notebook `2_incremental_load_fact.ipynb` demonstrates Delta Lake `MERGE INTO` patterns for late-arriving events.

### 5. Orchestration

- Notebook folders are designed for Databricks Workflows or Jobs; simply schedule each folder in sequence (setup → dimensions → facts) with environment parameters (paths, catalog names) passed via widgets.

### 6. Analytics (Gold Layer)

- Gold schema (`fmcg.gold`) serves KPIs such as revenue trends, product performance, and regional mix, consumable via Databricks SQL dashboards or downstream BI tools.

## Performance Considerations

- Filters applied early in the DAG to minimize shuffle.
- Joins follow a star-schema pattern (fact ↔ dimension). Broadcast hints added where appropriate.
- Tables partitioned by `order_date` to accelerate incremental reads.
- Incremental notebooks avoid full reloads by using CDC-style merges.

## Dataset

- Mock FMCG dataset (~90k historical records plus incremental deltas) stored under `0_data/`.
- Includes customers, products, gross price lists, and fact orders for both parent and child companies.
- Easily replaceable with your own extracts—just maintain the folder pattern `0_data/<entity>/<full|incremental>/*`.

## Pipeline Flow

1. Upload/ingest raw CSVs → Bronze tables.
2. Run `1_codes/1_setup/setup_catalog.ipynb` and `dim_date_table_creation.ipynb` to prepare the environment.
3. Execute dimension notebooks to populate curated Silver tables.
4. Run fact notebooks for full load or incremental refresh.
5. Surface Gold tables for dashboards and reporting.

## Challenges & Solutions

| Challenge                      | Solution                                                                               |
| ------------------------------ | -------------------------------------------------------------------------------------- |
| Schema drift between companies | Centralized normalization layer and shared utilities notebook.                         |
| Data quality gaps              | Validation + cleaning rules in Silver notebooks (null handling, type casting, dedupe). |
| Incremental complexity         | Delta Lake MERGE logic with load tracking metadata.                                    |
| Performance during backfills   | Partitioning + join optimizations, optional workload autoscaling in Databricks.        |

## Future Improvements

- Introduce Spark Structured Streaming for near-real-time ingestion.
- Embed Great Expectations or Delta Live Tables expectations for automated data-quality checks.
- Add workflow-level monitoring/alerting (Databricks Lakehouse Monitoring, MLflow metrics, or external APM).
- Extend architecture to additional regions by adding new data folders and parameterized notebook widgets.

## Key Learnings

- Designing medallion architectures for M&A scenarios.
- Building incremental ELT with Delta Lake `MERGE` patterns.
- Applying PySpark optimization techniques (partitioning, selective caching, broadcast joins).
- Documenting and visualizing lakehouse solutions for stakeholders.
