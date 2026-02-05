# Airflow Data Engineering Portfolio

This repository demonstrates the use of Apache Airflow for building data pipelines,
from basic DAGs to an end-to-end ETL workflow.

## Tech Stack
- Apache Airflow 2.x
- Python
- Docker & Docker Compose
- MySQL
- Pandas
- REST API
- Parquet

## DAGs

### 1. Simple Sequential DAG
- Uses BashOperator
- Demonstrates task dependency and execution order

### 2. TaskFlow API DAG
- Uses @dag and @task decorators
- Cleaner and more maintainable Airflow design

### 3. Workshop 4: ETL Pipeline
- Extract data from MySQL using MySqlHook
- Fetch currency conversion rate from REST API
- Transform and merge datasets
- Save analytics-ready Parquet files

## How to Run
```bash
docker-compose up -d
