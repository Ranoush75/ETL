ETL Checklist: Combined Standard Template
This document provides a unified, modular checklist to standardize ETL pipelines across source, destination, transformation, Medallion layers, and tool selection — organized by project lifecycle stage from Planning to Maintenance.

Table of contents
1. Planning & Requirements
2. Architecture & Design
3. Tool Selection
4. Ingestion & Source Connection
5. Transformation & Data Modeling
6. Data Quality & Testing
7. Deployment & Operations
8. Governance, Security & Compliance
9. Documentation & Maintenance
10. MCP Integration

---

**1) Planning & Requirements**
Capture source system details, data contracts, and data characteristics before any technical work begins.

**Source Identification**
 Source name
   Suggestions: CRM Sales DB | ERP Finance | Salesforce API | S3 Data Lake | Kafka Topic: orders
 Source domain (e.g., Sales, Finance, Ops)
   Suggestions: Sales | Finance | Operations | HR | Marketing | Customer
 Source owner / stewardship
   Suggestions: Data Engineering Team | IT Ops | Business Analytics | Vendor: Salesforce
 Data contract in place (Yes/No)
   Suggestions: Yes – v1.2 | No – pending | In progress | Refer to: contracts/sales.yaml
 Data format (e.g., JSON, Parquet, CSV, Avro)
   Suggestions: JSON | Parquet | CSV | Avro | ORC | Delta | XML
 Access method (batch, streaming, API, file drop, CDC)
   Suggestions: Batch – daily | Streaming – Kafka | REST API | File drop – SFTP | CDC – Debezium

**Data Characteristics**
 Data domain(s) covered
   Suggestions: Customer | Orders | Products | Finance | Inventory | Events
 Data freshness target (e.g., hourly, daily)
   Suggestions: Real-time | Hourly | Daily 6 AM UTC | Weekly | Near real-time (15 min)
 Data schema versioning strategy (static, evolving)
   Suggestions: Static – no changes expected | Evolving – monitored | Schema registry used
 Data types and formats supported
   Suggestions: String, Integer, Timestamp | Nested JSON | Binary | Decimal(18,4)
 Cardinality and granularity
   Suggestions: High – millions/day | Low – thousands/month | ~1 M rows/batch

---

**2) Architecture & Design**
Define destination, data models, transformation approach, and naming conventions.

**Destination Identification**
 Destination name
   Suggestions: Snowflake DWH | BigQuery Prod | Redshift Analytics | S3 Data Lake | Delta Lake
 Destination domain (e.g., Data Warehouse, Data Lake, Analytics Mart)
   Suggestions: Data Warehouse | Data Lake | Analytics Mart | BI Layer | Operational Store
 Destination owner / steward
   Suggestions: Data Engineering | BI Team | Analytics Team | Platform Team
 Data contracts referenced (Yes/No)
   Suggestions: Yes – v2.1 | No | Refer to: contracts/destination.yaml
 Target storage format (e.g., Parquet, ORC, Delta)
   Suggestions: Parquet | ORC | Delta | Iceberg | CSV | JSON

**Data Models & Schemas**
 Target schema versioning policy
   Suggestions: Additive changes only | dbt migrations | Flyway | Liquibase | Schema registry
 Table/view naming conventions
   Suggestions: snake_case | Prefix: dim_, fact_, stg_ | CamelCase | Documented in wiki
 Partitioning strategy (date, ingestion time)
   Suggestions: By date (ingestion_date) | By month (year, month) | By region | No partitioning
 Clustering strategy (if applicable)
   Suggestions: By customer_id | By event_type | By region | Not applicable
 Data lineage to destination (Yes/No)
   Suggestions: Yes – OpenLineage | Yes – dbt lineage graph | Yes – DataHub | Partial

**Transformation Approach**
 Declarative SQL (dbt, SQL-based)
   Suggestions: dbt Core v1.7 | dbt Cloud | SQL in Airflow operators | Stored procedures
 Programmatic transformations (Python, Spark)
   Suggestions: PySpark 3.4 | Python 3.11 + SQLAlchemy | Scala Spark | Pandas
 Hybrid approach (SQL + code for specialized logic)
   Suggestions: dbt SQL + Python models | SQL core + PySpark UDFs | dbt + custom macros
 Normalization level (normalized, denormalized)
   Suggestions: 3NF normalized | Denormalized wide tables | Hybrid – fact + dim | OBT
 Star/snowflake schema usage
   Suggestions: Star schema (Kimball) | Snowflake schema | Flat wide table | One Big Table
 Surrogate key strategy
   Suggestions: UUID v4 | MD5 hash key | Sequential integer | Composite natural key
 Slowly Changing Dimensions (SCD) handling
   Suggestions: SCD Type 1 – overwrite | SCD Type 2 – valid_from/valid_to | SCD Type 3 | Snapshot table
 Date/time dimensionality
   Suggestions: dim_date table | Unix timestamp | ISO 8601 | Timezone: UTC throughout

**Naming Conventions — Table & Object Naming Standards**
 Bronze table naming pattern defined
   Suggestions: brz_<source>_<entity> | raw_<source>_<entity> | bronze_<source>_<entity> | lnd_<source>_<entity> | ingest_<source>_<entity>
 Silver table naming pattern defined
   Suggestions: slv_<domain>_<entity> | silver_<domain>_<entity> | clean_<domain>_<entity> | stnd_<domain>_<entity> | conform_<domain>_<entity>
 Gold table naming pattern defined
   Suggestions: gld_<subject>_<fact> | gold_<subject>_<metric> | mart_<subject>_<entity> | agg_<subject>_<metric> | curated_<subject>_<entity>
 Schema / database naming convention defined per layer
   Suggestions: bronze / silver / gold | raw / clean / curated | ingest / conform / serve | landing / staging / presentation
 View naming convention defined
   Suggestions: v_<layer>_<entity> | vw_<layer>_<entity> | view_<entity> | rpt_<entity>
 Staging / temp table naming convention defined
   Suggestions: stg_<entity> | tmp_<entity> | work_<entity> | staging_<entity>
 Incremental / snapshot table suffix convention defined
   Suggestions: _inc | _snap | _hist | _delta | _full | _current | _archive
 Naming convention documented and enforced in CI/CD or linting
   Suggestions: dbt naming tests | regex linting in CI | pre-commit hooks | custom dbt macros | SQL Fluff rules

---

**3) Tool Selection**
Select the tools used at each stage. Add version, config, or hosting notes in the specification field.

**Ingestion / Source Connectors**
 Apache Kafka
 Apache NiFi
 Airbyte
 Fivetran
 Debezium (CDC)
 AWS Glue (Ingestion)
 Azure Data Factory
 GCP Pub/Sub
 Meltano
 Custom / Other ingestion tool

**Transformation**
 dbt (data build tool)
 Apache Spark / PySpark
 Apache Flink
 Pandas / Polars
 Plain SQL
 AWS Glue ETL
 Azure Synapse Analytics
 GCP Dataflow
 Databricks Notebooks
 Custom / Other transformation tool

**Orchestration**
 Apache Airflow
 Prefect
 Dagster
 Mage.ai
 AWS Step Functions
 Azure Data Factory (Orchestration)
 GCP Cloud Composer
 Custom / Other orchestration tool

**Storage / Destination**
 Snowflake
 Google BigQuery
 Amazon Redshift
 Databricks (Delta Lake)
 Apache Iceberg
 Azure Synapse / SQL Pool
 Amazon S3 (Data Lake)
 Azure ADLS Gen2
 Google Cloud Storage (GCS)
 PostgreSQL / MySQL
 Custom / Other destination

**Data Quality**
 Great Expectations
 dbt Tests
 Soda Core
 Monte Carlo
 Datafold
 Custom / Other data quality tool

**Observability & Lineage**
 DataHub
 Apache Atlas
 OpenLineage / Marquez
 Grafana
 Datadog
 AWS CloudWatch
 Custom / Other observability tool

**Version Control & CI/CD**
 Git (version control)
 GitHub Actions
 GitLab CI/CD
 dbt Cloud CI
 Docker / Docker Compose
 Terraform / IaC
 Custom / Other CI/CD tool

---

**4) Ingestion & Source Connection**
Configure connectivity, security, ingestion schedule, and land raw data into the Bronze layer.

**Connectivity & Security**
 Connection type (JDBC, REST, FTP, SFTP, SDK)
   Suggestions: JDBC | REST API | SFTP | SDK | Kafka | S3 | ADLS
 Authentication method (OAuth, API key, service account)
   Suggestions: OAuth 2.0 | API Key | Service Account | IAM Role | Basic Auth | mTLS
 Least-privilege access applied (Yes/No)
   Suggestions: Yes – read-only role | Yes – scoped IAM | No – remediation required
 Secrets stored in central vault (Yes/No)
   Suggestions: Yes – AWS Secrets Manager | Yes – HashiCorp Vault | Yes – Azure Key Vault | No – pending
 Network constraints (VPC, private endpoints)
   Suggestions: VPC peering | Private endpoint | IP whitelist | VPN tunnel | Public + firewall rules

**Ingestion Considerations**
 Idempotency strategy (upserts, deduplication, CDC)
   Suggestions: Upsert on primary key | Dedup on event_id | CDC merge | Full reload
 Ingestion window / schedule
   Suggestions: Daily 2 AM UTC | Hourly :00 | Real-time continuous | Weekly Sunday midnight
 Change data capture approach (log-based, trigger-based)
   Suggestions: Log-based – Debezium | Trigger-based | Timestamp watermark | Full snapshot
 Error handling policy (retries, backoff, DLQ)
   Suggestions: Retry 3× with backoff | DLQ to S3 | Alert on failure | Skip bad records + log
 Logging requirements (structured logs, trace IDs)
   Suggestions: Structured JSON logs | trace_id: correlation_id | CloudWatch | Splunk

**Bronze Layer — Data Landing**
 Raw data ingested without transformation
   Suggestions: JSON as-is – no transformation | Native Avro format preserved | Raw CSV in landing zone
 Schema-on-read approach defined
   Suggestions: Spark infer schema on read | Glue crawler | No schema enforcement | Delta auto schema detection
 Ingestion timestamp and source system metadata captured
   Suggestions: _ingested_at, _source_system, _file_name, _batch_id captured in every record
 Original file / record format preserved
   Suggestions: Original files in S3 raw/ prefix | ADLS landing container | GCS raw bucket
 Full historical retention policy set
   Suggestions: Indefinite raw storage | 7-year compliance retention | 90-day landing then archive to Glacier
 Deduplication strategy defined (or explicitly deferred)
   Suggestions: Deferred to silver layer | Event ID dedup at bronze | Primary key check | Not applicable – streaming
 Data lineage from source to bronze tracked
   Suggestions: OpenLineage on ingest event | DataHub source scan | Manual lineage documentation
 Load errors captured in dead-letter / error table
   Suggestions: Dead-letter path: s3://bucket/dlq/ | Error table: brz_errors | DLQ Kafka topic | CloudWatch alarm

---

**5) Transformation & Data Modeling**
Apply transformation rules, model Silver and Gold layers.

**Schema & Evolution**
 Schema evolution handling policy
   Suggestions: Additive columns only | Schema registry enforced | dbt contract | Manual approval gate
 Backward/forward compatibility strategies
   Suggestions: Backward compatible – old readers OK | Forward compatible | Full compatibility | Versioned endpoint
 Data type casting and precision rules
   Suggestions: CAST(col AS BIGINT) | DECIMAL(18,4) for money | TIMESTAMP WITH TIME ZONE | VARCHAR(255)

**Business Rules & Modeling**
 Business rule documentation location
   Suggestions: dbt model README | Confluence wiki | Git repo: /docs/rules | JIRA ticket references
 Data dictionary maintained (source-to-target mappings)
   Suggestions: Yes – dbt docs | Yes – Confluence | Yes – DataHub glossary | Partial
 Derived metrics and calculations documented
   Suggestions: Yes – documented in dbt | Yes – in BI semantic layer | Partial | No

**Idempotency & Determinism**
 Idempotent transforms (replay-safe)
   Suggestions: Yes – upsert on surrogate key | Yes – full refresh idempotent | Yes – deterministic SQL
 Deterministic outputs for given inputs
   Suggestions: Yes – no random() or now() calls | Yes – seeded deterministic | No – uses CURRENT_TIMESTAMP
 Handling of late-arriving data
   Suggestions: Watermark + reprocessing window | Allow up to 3-day late arrival | Ignored | Dead-letter queue

**Silver Layer — Standardization & Quality**
 Data type casting and format standardization applied
   Suggestions: CAST(price AS DECIMAL(18,4)) | CAST(event_ts AS TIMESTAMP WITH TIME ZONE) | VARCHAR normalised to lower
 Deduplication and null / default value handling applied
   Suggestions: ROW_NUMBER() OVER(PARTITION BY id ORDER BY updated_at DESC) | COALESCE(col, default) | drop_duplicates(subset=[id])
 Schema-on-write enforcement defined
   Suggestions: Delta schema enforcement mode: strict | dbt contract block | Avro schema registry | Parquet schema check
 Business key resolution and surrogate key assignment
   Suggestions: Surrogate: MD5(source_system||id) | UUID v4 | Lookup table join for canonical key
 PII masking / tokenization applied
   Suggestions: SHA256 hash on email/SSN | Tokenization via vault | Dynamic masking in Snowflake | Column encryption
 Data quality rules validated (range, null, uniqueness)
   Suggestions: Great Expectations suite: slv_suite | dbt tests: not_null, unique, range | Soda checks YAML
 Incremental merge / upsert strategy defined
   Suggestions: MERGE INTO silver ON primary_key | Delta MERGE upsert | INSERT OVERWRITE partition | dbt incremental
 Conformed dimensions aligned across domains
   Suggestions: Shared dim_customer across Sales + Finance | Canonical product hierarchy | ISO 3166 country codes
 Referential integrity checks applied
   Suggestions: FK validation: dbt relationship test | SQL assertion on orphan count | Soda referential check
 Audit columns added (updated_at, source_system, batch_id)
   Suggestions: updated_at TIMESTAMP, _source_system STRING, _batch_id STRING, _loaded_at TIMESTAMP

**Gold Layer — Business-Ready Delivery**
 Business logic and rules fully applied
   Suggestions: Revenue = qty * unit_price - discount | Churn = no purchase in 90 days | MRR calculation
 Aggregations, KPIs, and derived metrics computed
   Suggestions: Monthly revenue by region | DAU/MAU metrics | Cohort retention rates | NPS rollup
 Star / snowflake schema modeled for consumption
   Suggestions: fact_orders + dim_customer + dim_product + dim_date | Kimball star schema methodology
 Slowly Changing Dimensions (SCD) strategy implemented
   Suggestions: SCD Type 2: valid_from, valid_to, current_flag | Snapshot table approach
 Derived metrics and calculations documented
   Suggestions: Documented in dbt docs | Confluence metric catalog | DataHub business glossary
 Optimized for BI / analytics query patterns
   Suggestions: Snowflake cluster keys on dim_date | BigQuery BI Engine reservation | Materialized aggregates
 Materialized views or caches defined where appropriate
   Suggestions: Snowflake MV on daily_revenue | BigQuery scheduled query MV | dbt materialization: table

---

**6) Data Quality & Testing**
Validate data at ingestion, post-load, within transforms, and through automated tests.

**Ingestion Quality**
 Data quality checks during ingestion (Yes/No)
   Suggestions: Yes – null + range checks | Yes – schema validation | No – deferred to silver
 Metadata capture (source, timestamp, version)
   Suggestions: Yes – source, timestamp, batch_id | Partial – timestamp only | No
 Data contracts validated (Yes/No)
   Suggestions: Yes – Great Expectations | Yes – dbt tests | No – manual review

**Post-Load Validation**
 Post-load row count checks
   Suggestions: Yes – source vs dest row count | Delta check | Threshold: <1% variance
 Data quality checks after load
   Suggestions: Yes – Great Expectations | Yes – dbt tests | Yes – Soda | No
 Row-level integrity checks
   Suggestions: Yes – referential integrity SQL | Yes – uniqueness check | No
 Snapshotting / versioning on load
   Suggestions: Yes – SCD Type 2 | Yes – daily snapshot table | Delta log | No

**Transform Quality**
 Built-in data quality checks (range, null, uniqueness)
   Suggestions: dbt tests: not_null, unique, accepted_values | Great Expectations suite | Soda checks YAML
 Constraint enforcement (not null, referential integrity)
   Suggestions: NOT NULL on all key columns | FK checks via dbt relationship test | Unique constraints
 Data quality tests integrated in CI/CD
   Suggestions: Yes – dbt test step in CI | Yes – GE in pipeline | No | Planned for next sprint
 Data contracts aligned with downstream needs
   Suggestions: Yes – aligned with downstream contracts | Partial – in review | No – pending

**Testing Strategy**
 Unit tests for transformation functions
   Suggestions: pytest + dbt unit tests | Custom test harness | Not implemented | Planned
 Data quality tests for transformed data
   Suggestions: dbt tests | Great Expectations | Soda Core | Manual QA sign-off
 End-to-end tests with representative samples
   Suggestions: Yes – representative sample dataset | Yes – staging environment clone | No | Planned
 Test data management and masking
   Suggestions: Anonymized prod sample | Synthetic Faker data | Seeded fixtures | No masking – dev only

---

**7) Deployment & Operations**
Define load strategies, observability, performance, and recovery procedures.

**Load Strategy**
 Upsert vs. overwrite strategy
   Suggestions: Upsert on primary key | Full overwrite | Incremental append | SCD Type 2
 Bulk vs. incremental loading
   Suggestions: Incremental – watermark | Bulk – weekly | CDC merge | Micro-batch
 External table exposure (Yes/No)
   Suggestions: Yes – Athena | Yes – BigLake | No | Planned
 Staging area used prior to final load
   Suggestions: Yes – stg_ schema | Yes – temp tables | No – direct load

**Observability — Destination**
 Load latency tracking
   Suggestions: Grafana dashboard | Datadog APM | CloudWatch metrics | Manual checks
 Load success/failure dashboards
   Suggestions: Yes – Grafana | Yes – Datadog | Yes – CloudWatch | Not yet
 Alerting on load issues
   Suggestions: PagerDuty on failure | Slack webhook | Email alert | SNS topic | >5 min SLA breach

**Performance & Optimization**
 Incremental processing strategy
   Suggestions: dbt incremental model (unique_key) | Watermark on updated_at | Append-only partition | Full refresh
 Materialized views or caches where appropriate
   Suggestions: Yes – Snowflake materialized view | Yes – BigQuery scheduled MV | dbt materialization: table
 Resource sizing considerations
   Suggestions: Snowflake XS warehouse | 8-node Spark cluster | Autoscaling enabled | T-shirt size: M
 Query/transform performance monitoring
   Suggestions: Snowflake Query Profile | Spark UI | dbt Cloud performance tab | Grafana query latency

**Observability — Transforms**
 Metrics for transformation time, throughput
   Suggestions: Row count, duration, throughput | Airflow task duration metrics | Custom Prometheus counters
 Logging strategy (structured logs, correlation IDs)
   Suggestions: Structured JSON | correlation_id field | CloudWatch Logs | ELK Stack | Splunk
 Alerts for quality or performance degradations
   Suggestions: PagerDuty on failure | Slack webhook | Email | SNS | Alert: >10% row count drop

**Recovery & Rollback**
 Rollback procedure defined (Yes/No)
   Suggestions: Yes – Snowflake time travel | Yes – Delta log rollback | Yes – snapshot restore | No
 Point-in-time recovery readiness
   Suggestions: Yes – 7-day retention | Yes – Delta time travel | Yes – S3 versioning | No
 Reconciliation checks after load
   Suggestions: Yes – row count + checksum | Yes – record sampling | No

---

**8) Governance, Security & Compliance**
Enforce access controls, masking, audit, and lineage across the pipeline.

**Destination Governance**
 Access controls at destination (RBAC/ABAC)
   Suggestions: RBAC – roles: analyst, engineer | ABAC | Row-level security | Column masking
 Data masking/pseudonymization applied for PII/PHI
   Suggestions: Yes – SHA256 hash | Yes – tokenization | Yes – dynamic column mask | N/A – no PII
 Retention policy applied and documented
   Suggestions: 90 days hot / 1 year archive | 7 years compliance | Configurable TTL | No policy
 Audit logs enabled
   Suggestions: Yes – AWS CloudTrail | Yes – Snowflake query history | Yes – BigQuery audit | No

**Transform Security**
 Masking of sensitive fields within transforms
   Suggestions: SHA256 hash on email/SSN | Tokenization via vault | Dynamic data masking | Column-level encryption
 Access control for transformation code
   Suggestions: Git branch protection rules | Databricks table ACL | IAM policies | RBAC groups
 Secrets management for transformation jobs
   Suggestions: AWS Secrets Manager | HashiCorp Vault | Azure Key Vault | Env vars (dev only)

**Gold Layer Governance**
 Row / column-level access controls enforced
   Suggestions: Snowflake row-level security policy | BigQuery column-level policy tag | Databricks table ACL
 Data contracts with downstream consumers defined
   Suggestions: Contract v1.0: fields, SLA 99.9%, owner: BI Team | OpenSLO YAML in repo

**Lineage & Traceability**
 End-to-end lineage from bronze to gold documented
   Suggestions: Documented in DataHub lineage graph | dbt lineage UI | OpenLineage from source → bronze → silver → gold
 Lineage propagation (Yes/No)
   Suggestions: Yes – OpenLineage | Yes – DataHub | Partial | No

---

**9) Documentation & Maintenance**
Document transformation logic, maintain reusable modules, and govern change.

**Documentation**
 Transformation logic documented
   Suggestions: Yes – dbt docs auto-generated | Yes – Confluence | Yes – inline SQL comments | No
 Data model diagrams and lineage references
   Suggestions: dbdiagram.io | Lucidchart | draw.io | dbt lineage graph | Mermaid diagram in README
 Business glossary alignment
   Suggestions: Yes – DataHub business glossary | Yes – Confluence | Yes – dbt exposure docs | No

**Reusability & Governance**
 Reusable transformation modules
   Suggestions: dbt macros library | Python shared utility package | Spark shared UDF module | Config-driven templates
 Versioned transformation code
   Suggestions: Git tags + semver | dbt package versioning | Release branches | Changelog maintained
 Change management and approvals
   Suggestions: PR review required + 2 approvals | Change advisory board sign-off | Automated rollback | Feature flags

---

**10) MCP Integration**
Configure Model Context Protocol servers, data source connections, AI-assisted ETL, and MCP security.

**MCP Server Setup**
 MCP server runtime / host defined
   Suggestions: Local stdio process | Remote SSE server | Cloud-hosted MCP service | Docker container
 MCP transport protocol selected (stdio, SSE, HTTP)
   Suggestions: Transport: stdio | Transport: SSE | Transport: HTTP streaming
 MCP server version pinned and documented
   Suggestions: Version pinned in requirements.txt | Docker image tag fixed | package.json locked
 MCP server health monitoring in place
   Suggestions: Health check endpoint defined | Ping interval: 60s | Alert on MCP down

**Data Source Connections via MCP**
 Database MCP server configured (PostgreSQL / MySQL / SQLite)
   Suggestions: @modelcontextprotocol/server-postgres | mcp-server-mysql | mcp-server-sqlite
 Cloud storage MCP configured (S3 / GCS / ADLS)
   Suggestions: mcp-server-aws-s3 | mcp-server-gcs | mcp-server-adls
 Data warehouse MCP connected
   Suggestions: Snowflake MCP via JDBC | BigQuery MCP via REST | Redshift MCP connector | dbt Semantic Layer MCP
 REST / HTTP API MCP server configured
   Suggestions: mcp-server-fetch | Custom REST MCP wrapper | OpenAPI-to-MCP generated
 Orchestration tool MCP integration (Airflow / Dagster / Prefect)
   Suggestions: Airflow MCP (REST API) | Dagster GraphQL MCP | Prefect API MCP | dbt Cloud API MCP

**AI-Assisted ETL**
 LLM provider configured for pipeline assistance
   Suggestions: Claude claude-sonnet-4-6 via Anthropic API | OpenAI GPT-4o | Local Ollama model | Azure OpenAI endpoint
 Prompt templates for ETL task automation defined
   Suggestions: SQL generation prompt | Data quality check prompt | Schema mapping prompt | Anomaly explanation prompt
 AI-generated suggestions reviewed before use
   Suggestions: Human-in-the-loop approval gate | AI suggestions logged for audit | Staging-only auto-apply

**AI Agent Instructions**
 Tech stack confirmed: Python, SQL / PostgreSQL, ETL / Jupyter notebooks
   Suggestions: Python + SQL / PostgreSQL | Python + dbt | Python + Spark
 Agent explains what it will do and why before making any changes
   Suggestions: Yes – explains before writing | No – agent acts immediately
 Agent asks for confirmation before writing or editing code
   Suggestions: Yes – confirmation required | Auto-approved for low-risk edits
 Agent never creates a git commit unless explicitly asked
   Suggestions: Never – only on explicit request | Auto-commit on completion
 Code style: minimal, functions over classes, simple leading comment per function
   Suggestions: Minimal code | Functions over classes | Simple comment at start of function | No unnecessary error handling
 Verification: print() for output + logging module for pipeline history
   Suggestions: print() + logging.info() after each step | logging.basicConfig configured
 Agent suggests a unit test before moving to the next code block
   Suggestions: pytest unit test suggested before next block | doctest | Manual run check
 SQL: PostgreSQL default, query always shown before executing
   Suggestions: PostgreSQL syntax default | Query shown before execution | EXPLAIN ANALYZE before bulk ops
 All credentials stored in separate file, excluded from GitHub
   Suggestions: credentials.py (gitignored) | .env + .gitignore | AWS Secrets Manager
 Agent is concise, asks when unclear, never guesses
   Suggestions: Concise – no filler phrases | Ask when unclear – never guess

**AI Agent Frameworks**
 Claude Agent SDK (Anthropic)
   Suggestions: Version: | SDK: claude-agent-sdk | Transport: stdio / SSE
 LangChain / LangGraph
   Suggestions: Version: | Graph: LangGraph | Memory: in-memory / Redis
 LlamaIndex
   Suggestions: Version: | Index type: VectorStore / KG | LLM backend:
 CrewAI
   Suggestions: Version: | Agents: Researcher, Writer, Coder | Process: sequential / hierarchical
 AutoGen (Microsoft)
   Suggestions: Version: | Mode: AssistantAgent / GroupChat | Backend: OpenAI / local
 Semantic Kernel
   Suggestions: Version: | Kernel: Python / .NET | Planner: sequential / stepwise
 Haystack
   Suggestions: Version: | Pipeline: Haystack 2.x | Components: Retriever, Generator
 Prefect AI / Marvin
   Suggestions: Version: | Integration: Prefect flow | Model: GPT-4 / Claude
 Custom Python agent
   Suggestions: Framework: custom Python | Tools: defined as functions | Memory: stateless / Redis

**MCP Security & Governance**
 MCP access controls defined (read-only vs read-write)
   Suggestions: Read-only tools only | Write tools require approval | Tool allow-list defined | Scoped per environment
 Secrets managed securely for MCP connections
   Suggestions: AWS Secrets Manager | HashiCorp Vault | .env file (dev only) | Environment variable injection
 MCP audit logging enabled
   Suggestions: All tool calls logged with timestamp | Audit trail in CloudWatch | MCP request/response logged
 PII / sensitive data exposure via MCP restricted
   Suggestions: PII columns excluded from MCP reads | Masking applied before LLM context | Data classification reviewed
