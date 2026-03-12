# Simple Compact ELT/ETL Project Checklist

Use this as a practical run checklist for the full pipeline lifecycle.

## 1) Architecture & Scope
- [ ] Confirm pipeline pattern (`ELT` vs `ETL`) and document why it is used.
- [ ] Confirm source types (databases, APIs, files).
- [ ] Confirm orchestrator, extractor, loader, transformer, and monitoring tools.
- [ ] Define data layers and ownership: `raw`, `staging`, `intermediate`, `marts`.
- [ ] Confirm target warehouse/lake (Snowflake, BigQuery, Redshift, etc.).

## 2) Prerequisites & Environment Setup
- [ ] Python 3.9+ installed.
- [ ] Docker and Docker Compose installed.
- [ ] dbt CLI + correct adapter installed.
- [ ] Access credentials available for all sources and target systems.
- [ ] Repository cloned and project directory opened.
- [ ] Virtual environment created and activated.
- [ ] Project dependencies installed.

## 3) dbt Setup
- [ ] `~/.dbt/profiles.yml` created/updated.
- [ ] `dev` and `prod` targets configured (account, user, role, DB, warehouse, schema, threads).
- [ ] `dbt debug` passes.
- [ ] `dbt deps` completes successfully.

## 4) Infrastructure Bring-up
- [ ] Run infrastructure services with Docker Compose.
- [ ] Verify required services are healthy (PostgreSQL, Redis, Airflow).
- [ ] Confirm Airflow UI is reachable.

## 5) Pipeline Configuration
- [ ] `.env` file created in project root.
- [ ] Source DB variables set (host, port, db, user, password).
- [ ] Target warehouse variables set (account/db/schema/user/password/role/size).
- [ ] Runtime variables set (`PIPELINE_ENV`, `BATCH_SIZE`, `MAX_RETRIES`, `LOG_LEVEL`).
- [ ] `config.yaml` created/updated.

## 6) Source & Extraction Configuration
- [ ] Pipeline name, schedule, timeout, and failure notifications configured.
- [ ] Source list defined (name, type, schema, tables).
- [ ] Extraction mode selected (`full` or `incremental`).
- [ ] Watermark column defined for incremental loads.

## 7) Load Configuration
- [ ] Target platform confirmed.
- [ ] Raw landing schema configured.
- [ ] Write mode set correctly for raw (`append` for ELT raw layer).
- [ ] Raw-history retention approach confirmed.

## 8) Transform Configuration (dbt)
- [ ] dbt project path and target environment configured.
- [ ] Model layers selected (`staging`, `intermediate`, `marts`).
- [ ] dbt project structure validated (models/tests/macros/seeds/project file).
- [ ] Naming standards for `stg_*`, `int_*`, `dim_*`, `fct_*` confirmed.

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
- [ ] Logging and alerting are enabled and actionable.
- [ ] Retry and timeout behavior validated.
- [ ] Data quality checks mapped to SLAs/SLOs.
- [ ] Secrets and credentials are secured (no plaintext in repo).
- [ ] Access controls follow least-privilege principle.

## 14) Documentation & Handover
- [ ] Runbook for normal operations documented.
- [ ] Failure/recovery steps documented.
- [ ] Ownership and on-call responsibilities documented.
- [ ] Last update date recorded in project docs.

---

## Definition of Done (Project Level)
- [ ] Pipeline runs end-to-end on schedule.
- [ ] Data lands in `raw` and transforms to `marts` successfully.
- [ ] Data quality tests pass for critical models.
- [ ] Alerts trigger correctly for failure/SLA breach.
- [ ] Operations team can run and troubleshoot using the runbook.
