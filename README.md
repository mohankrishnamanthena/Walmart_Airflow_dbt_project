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
