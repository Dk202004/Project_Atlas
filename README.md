
# Project ATLAS
### An Autonomous, Self-Healing Data Engineering Platform

## Overview
Project ATLAS is an end-to-end Data Engineering platform designed to automate data ingestion, processing, transformation, quality validation, monitoring, and failure recovery.

The platform initially uses Databricks alongside locally hosted open-source technologies, with a future migration planned to Microsoft Azure.

## Technology Stack

- **Processing:** Databricks, PySpark, SQL
- **Streaming:** Apache Kafka
- **CDC:** Debezium
- **Database:** PostgreSQL
- **Storage:** Delta Lake
- **Orchestration:** Apache Airflow
- **Data Quality:** Great Expectations
- **Containerization:** Docker
- **Version Control:** Git and GitHub

## Architecture

The platform follows the Medallion Architecture:

- Bronze Layer – Raw data ingestion.
- Silver Layer – Cleansing, validation and deduplication.
- Gold Layer – Business-ready analytical datasets.

## Development Roadmap

1. Project setup and batch ingestion.
2. Incremental data processing.
3. Change Data Capture using Debezium and Kafka.
4. Real-time streaming with Databricks.
5. Data quality and validation.
6. Workflow orchestration.
7. Monitoring and self-healing mechanisms.
8. Migration to Azure.

## Project Status

🚧 Under Development
