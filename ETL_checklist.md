# ELT/ETL Project Checklist

Use this as a practical run checklist for the full pipeline lifecycle.

## 1) Architecture & Scope
- [ ] Confirm pipeline pattern (`ELT` vs `ETL`) and document why it is used.
- [ ] Confirm source types (databases, APIs, files).
- [ ] Confirm orchestrator, extractor, loader, transformer, and monitoring tools.
- [ ] Define data layers: `raw`, `staging`, `intermediate`, `marts`, Warehouse, Medallion Pipeline.
- [ ] Confirm target warehouse/lake (Snowflake, BigQuery, Redshift, PostgreSQL, etc.).

## 2) Prerequisites & Environment Setup
- [ ] Install Python 3.9+
- [ ] Install required Python libraries
- [ ] Docker and Docker Compose installed.
- [ ] dbt CLI + correct adapter installed.
- [ ] Save credentials for all sources and target systems in a `.env` file — SECURE FROM GitHub UPLOAD
- [ ] CLONE THE Repository and project directory opened.
- [ ] Create and activate virtual environment.
- [ ] Install project dependencies.

## 3) dbt Setup
- [ ] Create/update `~/.dbt/profiles.yml`
- [ ] Configure `dev` and `prod` targets databases (account, user, role, DB, warehouse, schema, threads).
- [ ] Run UNIT TESTS EACH STEP on the way

## 4) Infrastructure Bring-up
- [ ] Run infrastructure services with Docker Compose.
- [ ] Verify required services are healthy (PostgreSQL, Redis, Airflow).
- [ ] Confirm Airflow UI is reachable.

## 5) Pipeline Configuration
- [ ] Create/update `.env` file in project root.
- [ ] Set source DB credentials (host, port, db, user, password).
- [ ] Set target warehouse credentials (account/db/schema/user/password/role/size).
- [ ] Set runtime variables (`PIPELINE_ENV`, `BATCH_SIZE`, `MAX_RETRIES`, `LOG_LEVEL`).
- [ ] Create/update `config.yaml`

## 6) Source & Extraction Configuration
- [ ] Configure pipeline name, schedule, timeout, and failure notifications.
- [ ] Define source list (name, type, schema, tables).
- [ ] Select extraction mode (`full` or `incremental`).
- [ ] Define watermark column for incremental loads.

## 7) Load Configuration
- [ ] Confirm target platform.
- [ ] Configure raw landing schema.
- [ ] Set write mode correctly for raw (`append` for ELT raw layer).
- [ ] Confirm raw-history retention approach.

## 8) Transform Configuration (dbt)
- [ ] Configure project path and target environment.
- [ ] Select model layers (`staging`, `intermediate`, `marts`).
- [ ] Validate dbt project structure (models/tests/macros/seeds/project file).
- [ ] Define naming standards for `stg_*`, `int_*`, `dim_*`, `fct_*`.

## 9) Alerting & Notifications
- [ ] Slack webhook configured (if used).
- [ ] On-call email recipients configured.
- [ ] Notification events defined (`failure`, `sla_breach`).

## 10) Execution Checklist
- [ ] Full pipeline run validated.
- [ ] Extract-load stage-only run validated.
- [ ] Transform stage-only run validated.
- [ ] Date backfill execution validated.

## 11) dbt Run & Data Quality
- [ ] `dbt run` (all models) completes.
- [ ] Layer-level model runs (`staging`, `marts`) complete.
- [ ] Critical model run(s) complete (example: `fct_orders`).
- [ ] Source-scoped run(s) complete (example: `source:transactions_db+`).
- [ ] `dbt test` passes for all required layers.

## 12) Orchestration Operations
- [ ] Airflow DAG exists (example: `main_elt_pipeline`).
- [ ] Manual trigger tested.
- [ ] Scheduled execution verified.
- [ ] Run logs and task states reviewed after execution.

## 13) Monitoring, Reliability & Governance
- [ ] Enable logging and alerting.
- [ ] Validated retry and timeout behavior.
- [ ] Secrets and credentials are secured (no plaintext in repo).
- [ ] Access controls follow least-privilege principle.

## 14) Documentation & Handover
- [ ] Document runbook for normal operations.
- [ ] Document failure/recovery steps.
- [ ] Document last update date in project docs.

---

## Definition of Done (Project Level)
- [ ] Pipeline runs end-to-end on schedule.
- [ ] Data lands in `raw` and transforms to defined layers successfully.
- [ ] Data quality tests pass for critical models.

---

## 16) ETL Option Sections

### Extract type
- [ ] Full extract
- [ ] Incremental extract
- [ ] Change Data Capture (CDC)
- [ ] Snapshot extract

### Extract method
- [ ] Batch
- [ ] Streaming
- [ ] API pull
- [ ] File ingestion
- [ ] Database query extraction

### Extract techniques
- [ ] Watermarking
- [ ] Log-based CDC
- [ ] Trigger-based CDC
- [ ] Pagination
- [ ] Parallel extraction

### Load processing types
- [ ] Append
- [ ] Upsert
- [ ] Overwrite
- [ ] Merge
- [ ] Micro-batch

### Load methods
- [ ] Bulk load
- [ ] INSERT statements
- [ ] COPY command
- [ ] MERGE statement
- [ ] Streaming sink

### SCD options
- [ ] SCD Type 0
- [ ] SCD Type 1
- [ ] SCD Type 2
- [ ] SCD Type 3
- [ ] SCD Type 4
- [ ] SCD Type 6

### Data transformation options
- [ ] Standardization
- [ ] Aggregation
- [ ] Join and enrichment
- [ ] Filtering
- [ ] Mapping
- [ ] Derivation / calculated fields
- [ ] Normalization

### Data cleansing options
- [ ] Deduplication
- [ ] Null handling
- [ ] Type casting
- [ ] Format correction
- [ ] Outlier treatment
- [ ] Validation and rule checks

---

## 17) Medallion Architecture Customization

### Bronze Layer (Raw / Landing)
- [ ] Configure Bronze schema/database name.
- [ ] Define raw table naming pattern.
- [ ] Define ingestion metadata columns (`_ingested_at`, `_source`, `_batch_id`).
- [ ] Set retention and archival policy for raw data.

### Silver Layer (Standardized / Cleaned)
- [ ] Configure Silver schema/database name.
- [ ] Select data cleansing rules (dedup, null handling, type casting).
- [ ] Define conformed keys and surrogate key strategy.
- [ ] Configure incremental merge/upsert behavior.

### Gold Layer (Business / Consumption)
- [ ] Configure Gold schema/database name.
- [ ] Select business model pattern (star/snowflake/wide table).
- [ ] Configure serving strategy (tables/views/materialized views).
