%md

# Fleet & Delivery Performance Analytics

## 1. Project Overview

This project focuses on building an end-to-end data engineering solution for a courier and logistics company using Databricks.

The company operates across three hubs:
- Delhi
- Mumbai
- Bengaluru

The fleet consists of bikes, vans and trucks, which handle city and intercity deliveries.

The project uses four CSV datasets containing information about drivers, vehicles, routes and deliveries.

The objective is to build an automated data pipeline that ingests, cleans, validates and transforms raw data into business-ready analytical datasets.

## 2. Business Problem

The company faces challenges in monitoring delivery performance and fleet efficiency.

Key business problems:

- Difficulty identifying routes with frequent delivery delays.
- Limited visibility into driver performance.
- Difficulty monitoring vehicle breakdowns.
- Lack of visibility into vehicle load utilization.
- Manual data consolidation from multiple CSV files.
- Data quality issues such as duplicates, missing values and invalid timestamps.

## 3. Project Objectives

1. Ingest four CSV files into Databricks.
2. Preserve original records in the Bronze layer.
3. Clean and standardize records in the Silver layer.
4. Identify and separate invalid records.
5. Create Gold analytical tables.
6. Build an automated ETL pipeline.
7. Create business performance dashboards.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| PySpark | Data transformations |
| Delta Lake | Data storage |
| Unity Catalog | Data governance |
| Lakeflow SDP | ETL pipelines |
| Databricks SQL | Data analysis |
| AI/BI Dashboard | Visualization |

## 5. Architecture

The project follows Medallion Architecture:

- Bronze – Raw data ingestion.
- Silver – Data cleaning and validation.
- Gold – Business-level aggregations.

## 6. Expected Business Outcomes

- Monitor on-time delivery performance.
- Identify delayed routes.
- Evaluate driver performance.
- Monitor vehicle utilization.
- Identify vehicle breakdown delays.
- Provide reliable operational insights.
