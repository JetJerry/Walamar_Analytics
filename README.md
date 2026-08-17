# Walmart Data Engineering Project

This repository implements a small end-to-end data engineering workflow for Walmart retail data. Raw CSVs are loaded into a warehouse, transformed in dbt through bronze/silver/gold layers, and orchestrated with Airflow.

## Tech stack
- Python 3.12
- Airflow 3
- dbt Core
- PostgreSQL / Databricks-compatible warehouse
- Walmart demo dataset

## Project structure
- `walmart_dataset/` – raw Walmart CSV files and loader script
- `walmart_project/` – dbt models, snapshots, and project config
- `airflow/` – Airflow DAGs and Docker setup
- `main.py` – app entry point placeholder
- `.env` – local environment variables

## Data flow
1. Load raw Walmart CSVs into a warehouse
2. Build staged `silver_t` models for cleaned entities
3. Build joined `silver_b` business model
4. Create `gold` facts/dimensions for analytics
5. Run the orchestration DAG in Airflow

## Quick start
```bash
uv sync

# set environment variables in .env
# example: GHOST_CONN_STRING, Databricks credentials, etc.

python walmart_dataset/load_data.py

cd walmart_project

dbt deps
dbt run
dbt test
```

## Airflow
```bash
cd airflow
docker compose up -d
```

The DAG in `airflow/dags/orchestrate.py` runs CDC ingestion, dbt freshness checks, silver layer builds, and gold layer materializations. Replace the Databricks placeholders in that file before running it in production.

## Notes
- `walmart_project/models/source/sources.yml` defines the source tables.
- `walmart_project/models/silver_*` contains the cleaned and validated layer.
- `walmart_project/models/gold/*` contains final analytical models.
- The project is structured for demo and learning use, so connection details and credentials should be filled in before deployment.
