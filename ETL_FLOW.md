# ETL Project Flow Standard

## Purpose

- Define a standardized, repeatable ETL workflow for data pipelines.
- Ensure data quality, lineage, observability, and compliance.
- Provide guidance for new projects and onboarding.

---

## Architecture Overview

```
IBM Cloud CSV (raw)
       ↓
 Bronze_layer.ipynb   →  Survey_data1.csv + PostgreSQL
       ↓
 Silver_layer.ipynb   →  Survey_silver.csv (clean, normalized)
       ↓
     EDA.ipynb        →  Charts, stats, insights
```

---

## Layer Definitions

### 1. Bronze Layer — Raw Ingestion

**Goal:** Extract raw data from sources and perform minimal cleaning to create a reliable landing zone.

**Steps:**

1. **Import** data from the source (e.g., remote CSV via URL, REST API, or database).
2. **Select** relevant columns — drop columns that are not needed for analysis.
3. **Deduplicate** — identify and remove duplicate rows.
4. **Persist** output to:
   - A local CSV file (e.g., `Survey_data1.csv`)
   - A database table (e.g., PostgreSQL `survey` table via SQLAlchemy)

**Libraries:** `pandas`, `sqlalchemy`, `psycopg2`, `requests`

**Data Quality Checks:**

| Check              | Description                           |
| ------------------ | ------------------------------------- |
| Schema validation  | Confirm expected columns are present  |
| Duplicate removal  | Drop exact duplicate rows             |
| Row count logging  | Record row counts before and after    |

**Outputs:**

| Artifact           | Format   | Location                  |
| ------------------ | -------- | ------------------------- |
| `Survey_data1.csv` | CSV      | Local filesystem          |
| `survey` table     | Postgres | `localhost:1975/postgres` |

---

### 2. Silver Layer — Transformation & Cleaning

**Goal:** Transform and standardize the Bronze data into an analysis-ready dataset.

**Steps:**

1. **Load** the Bronze output (e.g., `Survey_data1.csv`).
2. **Validate** — confirm no duplicates remain.
3. **Normalize earnings:**
   - Convert periodic pay (monthly, weekly) to annual amounts.
   - Apply currency exchange rates to convert all values to USD.
   - Store the result in a new `earning` column.
4. **Handle missing values** — impute nulls in key columns using appropriate strategies (zero-fill for numeric, category-fill for categorical).
5. **Feature engineering:**
   - Count items in multi-value string columns (e.g., languages, databases per respondent).
   - Simplify categorical labels (e.g., shorten `EdLevel` values).
6. **Outlier treatment** — apply IQR-based detection and normalization grouped by relevant categories.
7. **Convert types** — cast columns to appropriate dtypes (`int`, `category`).
8. **Persist** output as `Survey_silver.csv`.

**Libraries:** `pandas`, `numpy`, `scipy`

**Transformations Reference:**

| Column                | Transformation                                        |
| --------------------- | ----------------------------------------------------- |
| `Employment`          | Split on space, keep second part, convert to category |
| `Gender`              | Map values (`Woman` → `Female`, `Man` → `Male`)      |
| `EdLevel`             | Extract education level, convert to category          |
| `Ethnicity`           | Split on space, keep first part, convert to category  |
| `YearsCode`, `Age`    | Floor values, fill NaN with 0, convert to int         |
| `CompTotal`           | Normalize to annual salary → `earning`                |
| `LanguageWorkedWith`  | Unpivot semicolon-separated values                    |
| `DatabaseWorkedWith`  | Unpivot semicolon-separated values, count per person  |

**Outputs:**

| Artifact              | Format | Description                |
| --------------------- | ------ | -------------------------- |
| `Survey_silver.csv`   | CSV    | Clean, normalized dataset  |
| `Survey_databases.csv`| CSV    | Unpivoted database records |

---

### 3. EDA Layer — Exploratory Data Analysis

**Goal:** Analyze and visualize the cleaned Silver data to answer business questions.

**Steps:**

1. **Load** the Silver output (e.g., `Survey_silver.csv`).
2. **Filter** to the relevant subset (e.g., USD compensation only, remove nulls and zeros).
3. **Perform analyses:**

| Topic          | Method                                                              |
| -------------- | ------------------------------------------------------------------- |
| Salary         | Box plots, violin plots of earning by employment; histogram         |
| Working Hours  | Violin plot of `WorkWeekHrs` by employment type                     |
| Demographics   | Bar charts for Ethnicity, Gender, Age (binned), Education           |
| Employment     | Pie chart of full-time vs part-time split                           |
| Correlations   | Heatmap of all numeric columns                                      |
| Statistical    | Chi-squared test between Employment and Age                         |

**Libraries:** `pandas`, `numpy`, `seaborn`, `matplotlib`, `scipy`

**Key Findings (reference values):**

- Mean annual earning ≈ \$98,684 USD (full-time, USD respondents)
- Most respondents work 40 hrs/week
- Most common education: Bachelor's degree (~60%)
- Age distribution peaks in the 20–40 range

---

## Data Quality Standards

Each layer must enforce the following quality gates before passing data downstream:

| Gate                | Bronze | Silver | EDA |
| ------------------- | :----: | :----: | :-: |
| No duplicate rows   | ✅     | ✅     | —   |
| No null primary keys| ✅     | ✅     | —   |
| Row count logged    | ✅     | ✅     | ✅  |
| Schema validated    | ✅     | ✅     | —   |
| Outliers handled    | —      | ✅     | —   |
| Types enforced      | —      | ✅     | —   |

---

## Data Lineage

Track data lineage at each step:

```
Source: IBM Cloud Storage CSV (85 columns, ~11,552 rows)
  → Bronze: 26 columns, 11,398 rows (deduped)
    → Silver: normalized, imputed, typed
      → EDA: filtered to USD, non-null subset
```

Each notebook should log:
- **Input:** source file/table name and row count
- **Transformations:** columns added, removed, or modified
- **Output:** destination file/table name and row count

---

## Observability

- Print `DataFrame.shape` after each major step.
- Use `DataFrame.info()` and `DataFrame.describe()` at layer boundaries.
- Log any rows dropped (duplicates, nulls, outliers) with counts.
- Save intermediate outputs so each layer can be re-run independently.

---

## Compliance & Security

- **Do not hard-code credentials** in notebooks. Use environment variables or a secrets manager.
- Store database connection strings in a `.env` file excluded via `.gitignore`.
- Do not commit raw data files containing PII to version control.
- Document any data anonymization or masking applied.

---

## Onboarding Checklist

For new team members joining this project:

- [ ] Clone the repository
- [ ] Set up a Python environment with required libraries (`pandas`, `numpy`, `seaborn`, `matplotlib`, `sqlalchemy`, `psycopg2`, `requests`, `scipy`)
- [ ] Configure PostgreSQL connection (host, port, database, credentials)
- [ ] Run `Bronze_layer.ipynb` to ingest raw data
- [ ] Run `Silver_layer.ipynb` to transform data
- [ ] Run `EDA.ipynb` to generate analysis and visualizations
- [ ] Review this document for project conventions
