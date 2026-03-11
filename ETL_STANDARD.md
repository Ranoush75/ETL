# ETL Pipeline Architecture Standard

> A standardized, repeatable checklist for designing and validating data pipelines.  
> Work through each section and tick the boxes that apply to your project.  
> Every **checked** item should be implemented, documented, and tested before the pipeline is promoted to production.

---

## Table of Contents

1. [Project Setup & Governance](#1-project-setup--governance)
2. [Source / Extraction Layer (Bronze)](#2-source--extraction-layer-bronze)
3. [Transformation Layer (Silver)](#3-transformation-layer-silver)
4. [Loading & Serving Layer (Gold)](#4-loading--serving-layer-gold)
5. [Data Quality & Validation](#5-data-quality--validation)
6. [Data Lineage & Cataloguing](#6-data-lineage--cataloguing)
7. [Observability & Monitoring](#7-observability--monitoring)
8. [Security & Compliance](#8-security--compliance)
9. [Performance & Scalability](#9-performance--scalability)
10. [CI/CD & Deployment](#10-cicd--deployment)
11. [Documentation & Onboarding](#11-documentation--onboarding)

---

## 1. Project Setup & Governance

### 1.1 Architecture Pattern
- [ ] **Medallion (Bronze / Silver / Gold)** — raw → clean → business-ready layers
- [ ] **Lambda** — batch + speed layers with a serving layer
- [ ] **Kappa** — stream-first, reprocessing via replay
- [ ] **ELT** — load raw first, transform inside the warehouse
- [ ] **ETL** — transform before loading into the target

### 1.2 Orchestration
- [ ] Choose an orchestration tool (Apache Airflow, Prefect, Dagster, dbt, Azure Data Factory, AWS Step Functions, etc.)
- [ ] Define DAG / workflow naming conventions
- [ ] Set retry policies and failure alerts for every task
- [ ] Schedule cadence documented (cron / event-driven / on-demand)
- [ ] Dependencies between pipelines mapped and versioned

### 1.3 Environment Strategy
- [ ] Separate environments defined: `dev` → `staging` → `production`
- [ ] Environment-specific configuration managed via secrets manager or `.env` files (never hard-coded)
- [ ] Infrastructure-as-Code (Terraform, Bicep, CloudFormation) used for reproducibility

---

## 2. Source / Extraction Layer (Bronze)

### 2.1 Source Inventory
- [ ] All source systems listed with owner, SLA, and data classification
- [ ] API sources: endpoint, authentication method, rate limits, and pagination strategy documented
- [ ] File sources (CSV, JSON, Parquet, XML): schema, delimiter, encoding documented
- [ ] Database sources: connection string templated; credentials in secrets manager
- [ ] Streaming sources (Kafka, Kinesis, Event Hub): topic/stream name and consumer group defined

### 2.2 Extraction Design
- [ ] **Full load** strategy chosen for small / non-incremental sources
- [ ] **Incremental load** strategy chosen (watermark column, CDC, log-based, or event-driven)
- [ ] Schema-on-read vs schema-on-write decided and documented
- [ ] Raw data stored as-is (no transformation at this stage)
- [ ] Raw files versioned or partitioned by ingestion date (`YYYY/MM/DD`)
- [ ] Idempotent extraction ensured — re-running does not create duplicates
- [ ] Source availability / connectivity checked before extraction begins

### 2.3 Bronze Storage
- [ ] Storage location and format decided (Data Lake, object storage, RDBMS staging table)
- [ ] File format chosen: Parquet (preferred), Avro, ORC, CSV, JSON
- [ ] Compression chosen (Snappy, GZIP, ZSTD)
- [ ] Retention policy defined for raw data
- [ ] Access controls applied to raw storage (principle of least privilege)

---

## 3. Transformation Layer (Silver)

### 3.1 Cleaning & Standardisation
- [ ] Duplicate records detected and removed (or flagged)
- [ ] Null / missing values handled: drop, impute, flag, or propagate — decision documented
- [ ] Data types enforced (dates, decimals, booleans, strings normalised)
- [ ] String standardisation applied (trim whitespace, lowercase/uppercase policy)
- [ ] Encoding issues resolved (UTF-8 enforced)
- [ ] Date/time fields converted to a single timezone (UTC recommended)

### 3.2 Business Rules & Enrichment
- [ ] Business rules written as versioned, testable functions / dbt models
- [ ] Lookup / reference data joins documented and sourced
- [ ] Derived columns and calculated fields defined with formulas
- [ ] Currency normalisation applied with exchange-rate source documented
- [ ] Unit normalisation applied (e.g., monthly → annual salary, km → miles)
- [ ] Multi-value columns exploded or aggregated with rationale documented

### 3.3 Schema Management
- [ ] Target schema defined with column names, types, and descriptions
- [ ] Schema evolution strategy chosen: backward-compatible, additive-only, versioned tables
- [ ] Schema change alerts configured (email, Slack, PagerDuty)
- [ ] Breaking schema changes go through a review process before deployment

### 3.4 Silver Storage
- [ ] Partitioning strategy defined (by date, region, category)
- [ ] Z-ordering / clustering applied for frequent query patterns
- [ ] Delta Lake / Iceberg / Hudi ACID transactions enabled if required
- [ ] Upsert / merge logic implemented correctly (SCD Type 1 or Type 2)

---

## 4. Loading & Serving Layer (Gold)

### 4.1 Target Systems
- [ ] Data warehouse tables modelled (Star schema, Snowflake schema, or flat wide tables)
- [ ] Analytical views / materialized views created for common query patterns
- [ ] Data marts scoped to business domain (Finance, Marketing, Operations, etc.)
- [ ] Write mode documented: overwrite, append, merge/upsert

### 4.2 Slowly Changing Dimensions (SCD)
- [ ] SCD Type 1 (overwrite) applied where only current state is needed
- [ ] SCD Type 2 (versioned rows) applied where history must be preserved
- [ ] Effective-from / effective-to dates populated
- [ ] Surrogate key strategy defined

### 4.3 Serving & Access
- [ ] BI tool connectivity tested (Power BI, Tableau, Looker, Superset)
- [ ] API / reverse-ETL outputs defined for operational systems
- [ ] Query performance benchmarked against SLA targets
- [ ] Row-level and column-level security applied where needed

---

## 5. Data Quality & Validation

### 5.1 Expectations / Constraints
- [ ] **Completeness**: not-null checks on critical columns
- [ ] **Uniqueness**: primary key / natural key uniqueness asserted
- [ ] **Validity**: value range, regex pattern, and allowed-values checks
- [ ] **Consistency**: cross-table and cross-system referential integrity checks
- [ ] **Timeliness**: record freshness check — data not older than X hours/days
- [ ] **Accuracy**: sample spot-checks or reconciliation against source counts

### 5.2 Tooling
- [ ] Great Expectations / Soda Core / dbt tests / custom framework chosen
- [ ] Quality checks run automatically on every pipeline execution
- [ ] Failed checks block pipeline promotion to next layer (hard stop or quarantine)
- [ ] Quarantine table / bucket configured for rejected records
- [ ] Quality scores tracked over time (pass rate dashboards)

### 5.3 Reconciliation
- [ ] Row counts reconciled source vs. Bronze vs. Silver vs. Gold
- [ ] Aggregated totals reconciled (sum of amounts, distinct counts)
- [ ] Reconciliation report generated and archived per run

---

## 6. Data Lineage & Cataloguing

### 6.1 Lineage
- [ ] Column-level lineage captured (dbt, OpenLineage, Marquez, Datahub, Atlan)
- [ ] Lineage stored and queryable (who wrote to this table, from where)
- [ ] Impact analysis possible — "if I change column X, what breaks downstream?"
- [ ] Pipeline run IDs attached to every output dataset

### 6.2 Data Catalogue
- [ ] All datasets registered in a catalogue (Azure Purview, Alation, Collibra, DataHub, Amundsen)
- [ ] Business glossary terms linked to physical columns
- [ ] Dataset owners and stewards assigned
- [ ] Tags applied: PII, confidential, public, domain labels
- [ ] Sample data available (with masking for sensitive data)

---

## 7. Observability & Monitoring

### 7.1 Pipeline Metrics
- [ ] Execution duration tracked per task and per pipeline
- [ ] Record counts (extracted, transformed, loaded, rejected) logged per run
- [ ] Data freshness timestamp logged and alerted on staleness
- [ ] Throughput (MB/s, rows/s) tracked for capacity planning

### 7.2 Alerting
- [ ] On-failure alerts configured (email, Slack, PagerDuty, Teams)
- [ ] SLA breach alerts configured (pipeline did not finish within expected window)
- [ ] Anomaly detection on record volumes (sudden drop/spike alerts)
- [ ] On-call runbook linked from every alert

### 7.3 Logging
- [ ] Structured JSON logs emitted for every pipeline step
- [ ] Log level standards defined: DEBUG, INFO, WARNING, ERROR, CRITICAL
- [ ] Logs shipped to centralised log store (ELK, Datadog, Azure Monitor, CloudWatch)
- [ ] Log retention policy set

### 7.4 Dashboards
- [ ] Pipeline health dashboard published (last run status, duration trend, error rate)
- [ ] Data quality score dashboard published
- [ ] Business KPI freshness dashboard published

---

## 8. Security & Compliance

### 8.1 Data Classification
- [ ] All columns classified: PII, sensitive, internal, public
- [ ] Classification stored in data catalogue and enforced at query time
- [ ] Legal / regulatory basis for processing each PII field documented (GDPR, CCPA, HIPAA)

### 8.2 Access Control
- [ ] Role-based access control (RBAC) applied to all storage layers
- [ ] Column masking / dynamic data masking applied to PII columns
- [ ] Row-level security applied where data is multi-tenant
- [ ] Service accounts use minimum required permissions
- [ ] Access reviews scheduled (quarterly at minimum)

### 8.3 Encryption & Secrets
- [ ] Data encrypted at rest (AES-256 or equivalent)
- [ ] Data encrypted in transit (TLS 1.2+)
- [ ] All secrets stored in a secrets manager (AWS Secrets Manager, Azure Key Vault, HashiCorp Vault)
- [ ] No credentials, tokens, or passwords committed to source control
- [ ] Secret rotation policy defined

### 8.4 Audit & Retention
- [ ] All data access logged for audit trail
- [ ] Retention and deletion policies implemented (right to erasure)
- [ ] Data lineage used to fulfil data subject access requests (DSAR)
- [ ] Backup and disaster recovery plan documented and tested

---

## 9. Performance & Scalability

### 9.1 Compute
- [ ] Compute tier right-sized for workload (spot/preemptible nodes for batch, dedicated for streaming)
- [ ] Autoscaling configured with min/max worker limits
- [ ] Resource quotas and cost budgets set per pipeline / team

### 9.2 Storage Optimisation
- [ ] Small-file problem addressed (compaction / coalesce strategy defined)
- [ ] Partition pruning validated on largest tables
- [ ] Stale statistics / table vacuuming scheduled

### 9.3 Query Optimisation
- [ ] Expensive joins reviewed and documented
- [ ] Broadcast hints or hash redistribution applied where appropriate
- [ ] Materialized views or result caching used for expensive aggregations

### 9.4 Load Testing
- [ ] Pipeline tested with representative production data volume
- [ ] Backfill strategy documented and tested (historical reload)
- [ ] Late-arriving data / out-of-order event handling tested

---

## 10. CI/CD & Deployment

### 10.1 Source Control
- [ ] All pipeline code stored in version-controlled repository (Git)
- [ ] Branch strategy defined (GitFlow, trunk-based)
- [ ] Code reviews required before merge to main/trunk
- [ ] Semantic versioning applied to pipeline releases

### 10.2 Automated Testing
- [ ] Unit tests for transformation logic (pure functions, dbt unit tests)
- [ ] Integration tests for end-to-end pipeline execution on sample data
- [ ] Contract tests for source schema stability
- [ ] Tests run on every pull request via CI (GitHub Actions, Azure DevOps, Jenkins, etc.)

### 10.3 Deployment Pipeline
- [ ] Automated deployment to staging on merge to main
- [ ] Manual promotion gate to production
- [ ] Blue/green or canary deployment strategy for zero-downtime releases
- [ ] Rollback procedure documented and tested

### 10.4 Configuration Management
- [ ] Environment variables externalised (no hard-coded values)
- [ ] Feature flags used for gradual rollout of new pipeline logic
- [ ] Pipeline parameters (file paths, table names, dates) passed at runtime

---

## 11. Documentation & Onboarding

### 11.1 Pipeline Documentation
- [ ] README for each pipeline covering: purpose, inputs, outputs, schedule, owner
- [ ] Data dictionary maintained for all output datasets
- [ ] Architecture diagram up to date (source → Bronze → Silver → Gold → consumers)
- [ ] Known limitations and edge cases documented

### 11.2 Runbooks
- [ ] Runbook for common failure scenarios (source unavailable, schema change, volume anomaly)
- [ ] Backfill / reprocessing runbook written and tested
- [ ] On-call escalation path documented

### 11.3 Onboarding
- [ ] New developer setup guide written (environment setup, credentials, first run)
- [ ] Glossary of domain terms linked to pipeline code
- [ ] Pair-programming or code-review sessions scheduled for new team members
- [ ] Links to relevant regulatory / compliance guidance provided

---

## Checklist Summary

Use the table below to track overall pipeline readiness before go-live.

| Area | Total Checks | Completed | % Done |
|------|-------------|-----------|--------|
| 1. Project Setup & Governance | | | |
| 2. Source / Extraction (Bronze) | | | |
| 3. Transformation (Silver) | | | |
| 4. Loading & Serving (Gold) | | | |
| 5. Data Quality & Validation | | | |
| 6. Data Lineage & Cataloguing | | | |
| 7. Observability & Monitoring | | | |
| 8. Security & Compliance | | | |
| 9. Performance & Scalability | | | |
| 10. CI/CD & Deployment | | | |
| 11. Documentation & Onboarding | | | |
| **Total** | | | |

---

> **How to use this document**  
> 1. Copy this file into your pipeline repository as `ETL_STANDARD.md`.  
> 2. Tick the boxes that are applicable to your project scope.  
> 3. For every ticked box, link or reference the artifact that satisfies it (code file, design doc, ticket).  
> 4. Review this checklist at each major milestone: design, dev-complete, staging sign-off, and production launch.  
> 5. Keep this file updated as the pipeline evolves.
