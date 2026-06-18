# CabPulse360 — NYC Yellow Taxi Operations Analytics

CabPulse360 is an end-to-end Data Engineering project built using NYC Yellow Taxi trip data. The project demonstrates how raw taxi data can be ingested, cleaned, validated, transformed, loaded into a data warehouse, and visualized through a dashboard.

The main goal of the project is to build a complete data pipeline using modern data engineering tools such as **Amazon S3, Databricks, Apache Spark, Snowflake, Airflow, and Streamlit**.

---

## Project Objective

The objective of CabPulse360 is to process NYC Yellow Taxi trip data and generate useful operational insights such as:

- Total trips
- Total passengers
- Average fare
- Average tip
- Total revenue
- Trips by pickup borough
- Payment type distribution
- Daily revenue trend
- Vendor history using SCD Type 2

---

## Tech Stack

| Component | Technology |
|---|---|
| Cloud Storage | Amazon S3 |
| Processing Engine | Databricks, Apache Spark |
| Data Lake Format | Delta Lake |
| Data Warehouse | Snowflake |
| Orchestration | Apache Airflow |
| Dashboard | Streamlit |
| Languages | Python, SQL |
| Data Format | CSV, Parquet |

---

## High-Level Architecture

```text
S3
 |
 v
Databricks Bronze Layer
 |
 v
Databricks Silver Layer
 |
 v
Data Quality Checks
 |
 v
Databricks Gold Layer
 |
 v
Export Gold Tables to S3 as Parquet
 |
 v
Snowflake
 |
 v
Streamlit Dashboard
```

---

## Pipeline Flow

```text
Raw CSV Files in S3
        ↓
Bronze Layer in Databricks
        ↓
Silver Layer in Databricks
        ↓
Data Quality Checks
        ↓
Gold Layer in Databricks
        ↓
Gold Parquet Export to S3
        ↓
Snowflake Staging Tables
        ↓
Snowflake Gold Views
        ↓
Streamlit Dashboard
```

---

## Data Source

The input data consists of NYC Yellow Taxi trip records stored in Amazon S3.

The dataset is divided into multiple batches:

```text
batch_01
batch_02
batch_03
batch_04
batch_05
```

Each batch contains trip data such as:

- Trip ID
- Vendor ID
- Pickup datetime
- Dropoff datetime
- Passenger count
- Trip distance
- Pickup location
- Dropoff location
- Fare amount
- Tip amount
- Toll amount
- Total amount
- Payment type

The project also uses reference data such as vendors, taxi zones, rate codes, payment types, and vendor name changes.

---

## S3 Folder Structure

```text
s3://cabpulse360-team2/
└── cabpulse360/
    ├── reference_data/
    │   ├── vendors.csv
    │   ├── taxi_zones.csv
    │   ├── rate_codes.csv
    │   ├── payment_types.csv
    │   └── vendor_name_changes.csv
    │
    ├── batch_data/
    │   ├── batch_01/
    │   ├── batch_02/
    │   ├── batch_03/
    │   ├── batch_04/
    │   └── batch_05/
    │
    └── gold_parquet/
        └── team2/
```

---

## Bronze Layer

The Bronze layer stores raw data from S3 into Databricks tables.

In this layer:

- Raw trip data is read from S3
- Reference data is read from S3
- Metadata columns are added
- Data is stored as Delta tables
- Batch-wise ingestion is handled

Metadata columns added in Bronze:

| Column | Description |
|---|---|
| `_batch_id` | Identifies the batch |
| `_loaded_at` | Load timestamp |
| `_source_file` | Source S3 file path |

The Bronze layer keeps the raw structure close to the source data.

---

## Silver Layer

The Silver layer is the cleaned and standardized layer.

In this layer:

- Data types are corrected
- Duplicate records are removed
- Invalid or inconsistent records are handled
- Derived columns are created
- Reference data is cleaned

Some derived columns created in Silver include:

| Column | Description |
|---|---|
| `TRIP_DATE` | Date of the trip |
| `PICKUP_HOUR` | Pickup hour |
| `TRIP_DURATION_MIN` | Duration of trip in minutes |
| `SPEED_MPH` | Average speed |
| `TIME_BLOCK` | Time period of the day |
| `FARE_CATEGORY` | Fare bucket |

Silver acts as the trusted cleaned layer for further processing.

---

## Data Quality Checks

Data Quality checks are performed **after the Silver layer**.

The purpose of DQ checks is to validate the cleaned Silver data before creating Gold tables.

DQ checks include:

- No duplicate trips
- No null important keys
- No zero passengers
- No negative fares
- No future trip dates
- No impossible trip distances
- Valid fare and amount values

Batch 04 contains intentional dirty data, so it is used to test the data quality checks.

In a production environment, DQ failures can be used to stop the pipeline or send alerts.

---

## Gold Layer

The Gold layer contains business-ready analytical tables.

This layer follows a star schema design.

### Dimension Tables

| Table | Description |
|---|---|
| `dim_date` | Date details |
| `dim_vendor` | Vendor details with SCD Type 2 |
| `dim_taxi_zone` | Taxi zone details |
| `dim_rate_code` | Rate code details |
| `dim_payment_type` | Payment type details |
| `dim_time_block` | Time block details |

### Fact Tables

| Table | Description |
|---|---|
| `fact_trips` | Main trip-level fact table |
| `fact_daily_zone_summary` | Daily zone-level summary |

The Gold layer is used for reporting, analytics, and dashboarding.

---

## SCD Type 2

The project implements SCD Type 2 in the vendor dimension.

This is used to track vendor name changes over time.

Example:

```text
CMT → CMT Digital
```

Instead of replacing the old vendor name, the project keeps both old and new records with effective dates.

---

## Export to S3

After Gold tables are created, they are exported back to S3 in Parquet format.

The export path is:

```text
s3://cabpulse360-team2/cabpulse360/gold_parquet/team2/
```

Each Gold table is exported as a folder containing Parquet files.

Example:

```text
gold_parquet/team2/fact_trips/
gold_parquet/team2/dim_vendor/
gold_parquet/team2/dim_taxi_zone/
```

---

## Snowflake Loading

Snowflake is used as the data warehouse.

Gold Parquet files from S3 are loaded into Snowflake staging tables. After loading, Gold views are created in Snowflake for dashboard usage.

Main Snowflake objects:

- Database: `CABPULSE360_DB`
- Schema: `STAGING`
- Schema: `GOLD`
- Warehouse: `CABPULSE360_WH`
- Stage: `cabpulse360_stage`

Since Spark exports data as folders, Snowflake loads data from folder paths.

Example:

```sql
COPY INTO STAGING.FACT_TRIPS
FROM @cabpulse360_stage/fact_trips/
FILE_FORMAT = parquet_format
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE
PATTERN = '.*[.]parquet';
```

---

## Streamlit Dashboard

The final dashboard is built using Streamlit inside Snowflake.

The dashboard shows:

- Total trips
- Total passengers
- Average fare
- Average tip
- Total revenue
- Daily revenue trend
- Trips by pickup borough
- Payment type distribution
- Vendor SCD2 history
- Sample trip records

---

## Airflow Orchestration

Apache Airflow is used to orchestrate the complete pipeline.

Since input files are already available in S3, the Airflow DAG does not upload files from local to S3.

The Airflow DAG flow is:

```text
run_bronze
    >> run_silver
    >> run_dq
    >> run_gold
    >> export_gold_to_s3
    >> refresh_snowflake
```

Airflow triggers Databricks notebooks and refreshes Snowflake tables.

---

## Airflow Connections

The project uses three Airflow connections:

| Connection ID | Purpose |
|---|---|
| `databricks_default` | To run Databricks notebooks |
| `aws_default` | To access AWS/S3 if required |
| `snowflake_default` | To refresh Snowflake tables |

---

## Airflow Requirements

The required packages are:

```txt
apache-airflow-providers-databricks
apache-airflow-providers-snowflake
apache-airflow-providers-amazon

```



---

## How to Run

### 1. Start Airflow

```bash
astro dev start
```

Open Airflow UI:

```text
http://localhost:8080
```

Default login:

```text
admin / admin
```

### 2. Configure Airflow Connections

Create these connections:

```text
databricks_default
aws_default
snowflake_default
```

### 3. Set Batch ID

Update the batch ID in the DAG:

```python
BATCH_ID = "batch_02"
```

For other batches:

```python
BATCH_ID = "batch_03"
BATCH_ID = "batch_04"
BATCH_ID = "batch_05"
```

### 4. Trigger DAG

In Airflow UI:

```text
DAGs → cabpulse360_team2_pipeline → Trigger DAG
```

Monitor the tasks in Graph view.

### 5. Verify Databricks

Check Gold table count:

```sql
SELECT COUNT(*)
FROM cabpulse_team2.cabpulse360_gold_team2.fact_trips;
```

### 6. Verify Snowflake

Check Snowflake table count:

```sql
SELECT COUNT(*)
FROM GOLD.FACT_TRIPS;
```

### 7. Open Streamlit Dashboard

Open the Streamlit app inside Snowflake and refresh the dashboard.

---

## Important Design Points

- Bronze stores raw batch data with metadata
- Bronze ingestion is made idempotent to avoid duplicate batch loads
- Silver cleans and standardizes data
- DQ checks happen after Silver
- Gold creates business-ready tables
- Snowflake stores the final analytical tables
- Streamlit visualizes KPIs and trends
- Airflow orchestrates the complete flow

---


## Final Outcome

CabPulse360 successfully implements a complete Data Engineering pipeline using:

- Amazon S3 for raw and exported data
- Databricks for data processing
- Silver-level data quality checks
- Gold dimensional modeling
- Snowflake for warehousing
- Streamlit for visualization
- Airflow for orchestration

The project demonstrates practical data engineering concepts such as batch ingestion, data cleaning, data quality validation, star schema design, SCD Type 2, Parquet export, warehouse loading, and dashboarding.

---


