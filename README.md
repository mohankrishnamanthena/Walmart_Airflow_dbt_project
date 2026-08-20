# Walmart Airflow + dbt Project

## Overview

This project implements a data engineering workflow for processing Walmart sales data using Apache Airflow and dbt.

Apache Airflow is used to orchestrate the pipeline, while dbt is used to perform SQL-based data transformations and create structured analytical models.

The project demonstrates how workflow orchestration and data transformation tools can be combined to build a maintainable and automated data pipeline.

---

## Objectives

The main objectives of this project are:

- Process Walmart sales data through a structured pipeline.
- Use Apache Airflow to orchestrate pipeline tasks.
- Use dbt for SQL-based data transformation.
- Create structured data models from the source data.
- Apply data quality checks where applicable.
- Automate the execution of the data workflow.
- Demonstrate an industry-relevant Data Engineering workflow.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Apache Airflow | Workflow orchestration |
| dbt | Data transformation and modeling |
| SQL | Data transformation and analysis |
| Python | Supporting pipeline logic |
| Docker | Containerized development environment |
| Git | Version control |

---

## Architecture

The project follows a simple orchestration and transformation workflow:

```text
              Walmart Dataset
                     │
                     ▼
              Data Pipeline
                     │
                     ▼
              Apache Airflow
                     │
                     ▼
                  dbt
                     │
                     ▼
             SQL Transformations
                     │
                     ▼
              dbt Data Models
                     │
                     ▼
             Analytical Dataset


Project Structure
airflow_dbt_project/
│
├── dags/
│   └── Airflow DAG files
│
├── dbt/
│   ├── models/
│   ├── tests/
│   ├── dbt_project.yml
│   └── other dbt configuration files
│
├── docker-compose.yml
│
└── README.md

Airflow Workflow
Start
  │
  ▼
Source Data
  │
  ▼
Airflow DAG
  │
  ▼
Execute Pipeline Tasks
  │
  ▼
Run dbt Transformations
  │
  ▼
Complete

dbt workflow
Source Data
     │
     ▼
dbt Models
     │
     ▼
SQL Transformations
     │
     ▼
Transformed Data


Pipeline Execution
1. Walmart data is provided as the source.
          ↓
2. Airflow starts the pipeline.
          ↓
3. Airflow executes the configured tasks.
          ↓
4. dbt transformations are executed.
          ↓
5. SQL models transform the data.
          ↓
6. dbt tests validate the transformed data.
          ↓
7. Final transformed data is available for analysis.

Data Engineering Concepts Demonstrated

This project demonstrates several important Data Engineering concepts:

Workflow Orchestration

Apache Airflow is used to coordinate and automate pipeline tasks.

Data Transformation

dbt is used to transform raw/source data using SQL.

Data Modeling

dbt models organize transformed data into structured datasets.

Data Quality

dbt tests can be used to validate the quality and consistency of transformed data.

Containerization

Docker provides a reproducible environment for running the project.



