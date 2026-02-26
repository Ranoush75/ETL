There are 3 notebooks in this project

Bronze_layer.ipynb
EDA.ipynb
Silver_layer.ipynb
Together they form a complete ETL + EDA pipeline on a Stack Overflow IT Professional Survey dataset 

1. Bronze_layer.ipynb — Raw Ingestion
Purpose: Extract raw data and do minimal cleaning (the "landing zone").

Steps:

Imports pandas, sqlalchemy, psycopg2, requests
Attempts to pull data from a REST API (requests.get)
Loads the main dataset from IBM's cloud storage (CSV with 85 columns)
Drops 59 irrelevant columns (e.g. Hobbyist, SocialMedia, BlockchainIs, etc.), keeping 26 key columns
Checks for and removes 154 duplicate rows → 11,398 clean rows remain
Saves output to:
A local CSV: Survey_data1.csv
A PostgreSQL table (survey) via SQLAlchemy

2. Silver_layer.ipynb — Transformation & Cleaning
Purpose: Transform and standardize the raw Bronze data into an analysis-ready dataset.

Steps:

Loads Survey_data1.csv from Bronze
Basic quality check (confirms 0 duplicates remain)
Normalizes earnings — unifies compensation to annual USD:
Converts periodic pay (monthly/weekly) to annual
Applies currency exchange rates to convert all currencies → USD
Creates a new earning column
Handles missing values — imputes nulls in key columns
Feature engineering: counts languages and databases per respondent (turns multi-value string columns into numeric counts)
Cleans categorical columns like EdLevel → shortened Education labels
Saves final output as Survey_silver.csv

3. EDA.ipynb — Exploratory Data Analysis
Purpose: Analyze and visualize the cleaned Silver data to answer 6 business questions.

Analyses performed:

Topic	What's done
Salary	Box plots & violin plots of earning by employment type; histogram of earning distribution
Working Hours	Distribution of WorkWeekHrs by full-time vs part-time (violin plot)
Demographics	Bar charts for Ethnicity, Gender, Age (binned into decades), Education
Employment	Pie chart of full-time vs part-time split
Correlations	Heatmap of all numeric columns (earning, Age, YearsCode, WorkWeekHrs, etc.)
Statistical tests	Chi-squared test between Employment and Age to check for significant relationships
Key findings visible in outputs:

Mean annual earning: ~$98,684 USD (full-time USD respondents)
Most respondents work 40 hrs/week
~70% identify as White, ~89% as Male
Most common education: Bachelor's degree (~60%)
Age distribution peaks in the 20–30 and 30–40 bins
Overall Architecture

IBM Cloud CSV (raw)
       ↓
 Bronze_layer.ipynb   →  Survey_data1.csv + PostgreSQL
       ↓
 Silver_layer.ipynb   →  Survey_silver.csv (clean, normalized)
       ↓
     EDA.ipynb        →  Charts, stats, insights