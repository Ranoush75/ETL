# Data Pipeline Documentation

> A comprehensive guide to understanding, configuring, and operating the ELT data pipeline.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Setup & Installation](#setup--installation)
3. [Configuration](#configuration)
4. [Usage & Running](#usage--running)

---

## Architecture Overview

The data pipeline follows an **ELT (Extract, Load, Transform)** pattern — raw data is first loaded into the target data warehouse, where transformations are applied using the warehouse's native compute engine.

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Sources   │────▶│    Extract      │────▶│      Load        │────▶│    Transform    │
│             │     │                 │     │                  │     │                 │
│ - Databases │     │ - API calls     │     │ - Raw schema     │     │ - dbt models    │
│ - APIs      │     │ - File reads    │     │ - Data Warehouse │     │ - SQL logic     │
│ - Files     │     │ - DB queries    │     │ - Data Lake      │     │ - Enrichment    │
└─────────────┘     └─────────────────┘     └──────────────────┘     └─────────────────┘
                                                                               │
                                                                  ┌────────────▼────────────┐
                                                                  │       Monitoring        │
                                                                  │  - Logging / Alerting   │
                                                                  │  - Data quality checks  │
                                                                  └─────────────────────────┘
```

### Why ELT?

Unlike ETL, ELT leverages the scalability of modern cloud warehouses (Snowflake, BigQuery, Redshift) to perform transformations *after* loading. This means:

- **Faster ingestion** — raw data lands in the warehouse immediately
- **Full history preserved** — raw layer is never overwritten
- **Flexible transformations** — models can be rebuilt without re-extracting
- **Warehouse-native compute** — no separate transformation cluster needed

### Key Components

| Component | Description | Technology |
|-----------|-------------|------------|
| Orchestrator | Schedules and manages pipeline runs | Apache Airflow / Prefect |
| Extractor | Pulls raw data from source systems | Fivetran / Airbyte / Python |
| Loader | Writes raw data directly to warehouse | SQLAlchemy / Snowpipe |
| Transformer | Applies business logic inside the warehouse | dbt (data build tool) |
| Monitor | Tracks pipeline health and data quality | Elementary / Grafana |

### Data Layers

```
warehouse/
├── raw/          ← Exact copy of source data (never modified)
├── staging/      ← Light cleaning, type casting, renaming
├── intermediate/ ← Joins, aggregations, business logic
└── marts/        ← Final tables consumed by BI tools / analysts
```

---

## Setup & Installation

### Prerequisites

- Python 3.9+
- Docker & Docker Compose
- dbt CLI (`pip install dbt-snowflake` or relevant adapter)
- Access credentials for source and target systems

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/elt-pipeline.git
cd elt-pipeline
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
.venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure dbt Profile

Create or update `~/.dbt/profiles.yml`:

```yaml
elt_pipeline:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: your_account
      user: your_user
      password: your_password
      role: TRANSFORMER
      database: ANALYTICS
      warehouse: COMPUTE_WH
      schema: dbt_dev
      threads: 4
    prod:
      type: snowflake
      account: your_account
      user: loader_user
      password: your_password
      role: TRANSFORMER
      database: ANALYTICS
      warehouse: COMPUTE_WH
      schema: analytics
      threads: 8
```

### 5. Start Infrastructure Services

```bash
docker-compose up -d
```

Services started:
- **PostgreSQL** — Airflow metadata database
- **Redis** — Airflow task queue backend
- **Airflow** — Pipeline orchestration UI (http://localhost:8080)

### 6. Verify dbt Setup

```bash
dbt debug        # Checks connection and config
dbt deps         # Installs dbt packages
```

---

## Configuration

All configuration is managed via environment variables and a `config.yaml` file.

### Environment Variables

Create a `.env` file in the project root:

```env
# Source Database
SOURCE_DB_HOST=localhost
SOURCE_DB_PORT=5432
SOURCE_DB_NAME=source_db
SOURCE_DB_USER=pipeline_user
SOURCE_DB_PASSWORD=your_password

# Target Warehouse
TARGET_WAREHOUSE=snowflake
TARGET_ACCOUNT=your_account
TARGET_DB_NAME=analytics
TARGET_SCHEMA=raw
TARGET_USER=loader_user
TARGET_PASSWORD=your_password
TARGET_ROLE=LOADER
TARGET_WAREHOUSE_SIZE=MEDIUM

# Pipeline Settings
PIPELINE_ENV=production           # development | staging | production
BATCH_SIZE=50000
MAX_RETRIES=3
LOG_LEVEL=INFO
```

### `config.yaml` Structure

```yaml
pipeline:
  name: "main-elt-pipeline"
  schedule: "0 2 * * *"           # Daily at 2:00 AM UTC
  timeout_minutes: 180
  notify_on_failure: true

sources:
  - name: transactions_db
    type: postgresql
    schema: public
    tables:
      - orders
      - customers
      - products
    extraction_mode: incremental    # full | incremental
    watermark_column: updated_at

load:
  target: snowflake
  raw_schema: raw                   # All sources land here first
  write_mode: append                # ELT always appends to raw

transform:
  tool: dbt
  project_path: ./dbt_project
  target: production
  models:
    - staging
    - intermediate
    - marts

alerts:
  slack_webhook: "https://hooks.slack.com/services/..."
  email:
    - oncall@yourcompany.com
  notify_on:
    - failure
    - sla_breach
```

### dbt Project Structure

```
dbt_project/
├── models/
│   ├── staging/          ← stg_* models (1:1 with raw tables)
│   ├── intermediate/     ← int_* models (joins & logic)
│   └── marts/            ← dim_* and fct_* models
├── tests/                ← data quality tests
├── macros/               ← reusable SQL snippets
├── seeds/                ← static reference data (CSV)
└── dbt_project.yml
```

---

## Usage & Running

### Run the Full ELT Pipeline

```bash
python pipeline/run.py --env production
```

### Run a Specific Stage

```bash
# Extract & Load only (raw ingestion)
python pipeline/run.py --stage extract-load

# Transform only (dbt run)
python pipeline/run.py --stage transform
```

### Run dbt Models Directly

```bash
# Run all models
dbt run

# Run a specific layer
dbt run --select staging
dbt run --select marts

# Run a single model
dbt run --select fct_orders

# Run models downstream of a source
dbt run --select source:transactions_db+
```

### Run with Date Backfill

```bash
python pipeline/run.py --start-date 2024-01-01 --end-date 2024-01-31
```

### Run Data Quality Tests

```bash
dbt test                           # All tests
dbt test --select marts            # Tests for marts layer only
```

### Trigger via Airflow

Navigate to `http://localhost:8080`, find the DAG named `main_elt_pipeline`, and trigger a manual run or inspect the schedule.

---

*Last updated: March 2026 — Data Engineering Team*
