# Data Pipelines and ELT

## Summary

Modern data pipeline architectures focusing on Extract, Load, Transform (ELT) patterns where transformation happens in the data warehouse. ELT leverages cloud data warehouse computing power and enables more flexible, scalable data processing compared to traditional ETL.

## Key Concepts

- **ELT vs ETL**: Transform in warehouse vs before loading
- **Data orchestration**: Airflow, Dagster, Prefect
- **Incremental loading**: CDC, watermarks, partitions
- **Data quality checks**: Validation, monitoring, alerting
- **Idempotent pipelines**: Safe re-runs and backfills
- **dbt (data build tool)**: SQL-based transformations
- **Data lineage**: Tracking data flow and dependencies

## Keywords

ELT, ETL, extract load transform, data pipeline, data orchestration, Apache Airflow, Dagster, Prefect, dbt, data build tool, incremental loading, change data capture, CDC, watermark, data quality, great expectations, data validation, idempotent, backfill, data lineage, data catalog, metadata, DAG, directed acyclic graph, task dependencies, scheduling, workflow, batch processing, stream processing, data freshness