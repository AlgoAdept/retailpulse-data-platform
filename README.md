
# RetailPulse

### End-to-End E-commerce Data Engineering Platform

RetailPulse is a personal Data Engineering portfolio project designed to simulate the data infrastructure of a growing e-commerce business.

The project demonstrates the complete lifecycle of transactional data, from application-level data generation and PostgreSQL storage to data ingestion, orchestration, warehouse transformations, analytics, and secure data sharing.

## Technology Stack

| Component | Technology |
|---|---|
| Storefront | Streamlit |
| Application Logic | Python |
| Product Catalogue | DummyJSON API |
| Transactional Database | PostgreSQL |
| Data Warehouse | Snowflake |
| Data Ingestion | Python |
| Orchestration | Apache Airflow |
| Transformations | dbt Core |
| Data Quality | dbt Tests + SQL |
| Analytics | Metabase |
| Infrastructure | Docker Compose |
| Version Control | Git + GitHub |

## Architecture

```text
Streamlit Storefront
        |
        v
    PostgreSQL
        |
        v
 Python Ingestion
        |
        v
 Snowflake RAW
        |
        v
 dbt Transformations
        |
        v
 STAGING → CORE → MART
        |
        v
 Data Quality
        |
   +----+-----+
   |          |
Metabase   Secure Data
Dashboards   Sharing
```

Apache Airflow will orchestrate ingestion, transformations, quality checks, and audit tasks.

## Project Objectives

- Build a functional e-commerce application.
- Design a normalized PostgreSQL transactional database.
- Implement full and incremental data ingestion.
- Manage watermarks, deduplication, and idempotency.
- Build a layered Snowflake data warehouse.
- Orchestrate workflows using Apache Airflow.
- Develop dimensional models and SCD Type 2 using dbt.
- Implement data quality and reconciliation.
- Create business intelligence dashboards.
- Demonstrate pipeline failure handling and recovery.

## Project Status

**Current Phase:** Phase 1 – Repository and PostgreSQL Setup

**Development Status:** Initial repository setup.

## Important Notes

- All application data will be synthetic.
- DummyJSON will only provide sample product catalogue information.
- PostgreSQL will remain the persistent transactional source of truth.
- Credentials and secrets will never be committed to Git.
- Documentation will reflect actual implementation status.

## Repository Structure

The repository is organized into frontend, database, ingestion, dbt, tests, and documentation modules.

Additional components will be introduced as their implementation phases begin.

