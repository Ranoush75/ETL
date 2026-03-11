# ETL + EDA Pipeline — Stack Overflow IT Survey

A complete **Extract → Transform → Analyze** pipeline built on the Stack Overflow IT Professional Survey dataset.

> For the standardized ETL project flow and onboarding guide, see **[ETL_FLOW.md](ETL_FLOW.md)**.

## Architecture

```
IBM Cloud CSV (raw)
       ↓
 Bronze_layer.ipynb   →  Survey_data1.csv + PostgreSQL
       ↓
 Silver_layer.ipynb   →  Survey_silver.csv (clean, normalized)
       ↓
     EDA.ipynb        →  Charts, stats, insights
```

## Notebooks

### 1. Bronze_layer.ipynb — Raw Ingestion

**Purpose:** Extract raw data and perform minimal cleaning (the "landing zone").

- Loads the dataset from IBM cloud storage (CSV, 85 columns)
- Drops 59 irrelevant columns, keeping 26 key columns
- Removes 154 duplicate rows → 11,398 clean rows
- Saves output to `Survey_data1.csv` and a PostgreSQL `survey` table

### 2. Silver_layer.ipynb — Transformation & Cleaning

**Purpose:** Transform and standardize the Bronze data into an analysis-ready dataset.

- Loads `Survey_data1.csv` and confirms 0 duplicates remain
- Normalizes earnings to annual USD (converts periodic pay, applies exchange rates)
- Imputes missing values in key columns
- Engineers features (language/database counts, simplified education labels)
- Saves output as `Survey_silver.csv`

### 3. EDA.ipynb — Exploratory Data Analysis

**Purpose:** Analyze and visualize the cleaned Silver data to answer business questions.

| Topic            | Analysis                                                                 |
| ---------------- | ------------------------------------------------------------------------ |
| Salary           | Box plots & violin plots of earning by employment; histogram             |
| Working Hours    | Violin plot of `WorkWeekHrs` by employment type                          |
| Demographics     | Bar charts for Ethnicity, Gender, Age (binned), Education                |
| Employment       | Pie chart of full-time vs part-time split                                |
| Correlations     | Heatmap of all numeric columns                                           |
| Statistical Tests| Chi-squared test between Employment and Age                              |

**Key Findings:**

- Mean annual earning ≈ \$98,684 USD (full-time, USD respondents)
- Most respondents work 40 hrs/week
- Most common education: Bachelor's degree (~60%)
- Age distribution peaks in the 20–40 range

## Requirements

- Python 3.x
- `pandas`, `numpy`, `seaborn`, `matplotlib`, `sqlalchemy`, `psycopg2`, `requests`, `scipy`
- PostgreSQL (for Bronze layer persistence)