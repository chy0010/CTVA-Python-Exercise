# 🌤️ Weather Data Engineering Pipeline
*A complete end-to-end data engineering project built for the Corteva coding exercise.*

## 📘 Overview
This project demonstrates a full data-engineering workflow using historical weather datasets.
It evaluates multiple real-world Data Engineer skills:

- Data ingestion (ETL)
- Data modeling (raw + aggregated layers)
- Data cleaning & transformation
- SQL-based analytics
- REST API design (FastAPI)
- Engineering best practices (logging, idempotency, pagination)
- AWS deployment planning (optional)

- ## 1️⃣ Data Understanding
Each weather file corresponds to a single station and contains daily records:

| Column            | Description        |
|-------------------|--------------------|
| Date              | YYYYMMDD           |
| Max Temperature   | Tenths of °C       |
| Min Temperature   | Tenths of °C       |
| Precipitation     | Tenths of mm       |
| Missing Values    | -9999              |

These raw text files must be validated, cleaned, modeled, and exposed through APIs.

## 2️⃣ Data Modeling

### 📂 Raw Weather Observations Table
Stores each daily weather record exactly as provided.

Key design choices:
- `station_id` + `date` is **unique**
- Missing values → **NULL**
- Values stored in *tenths* units for precision

- ### 📂 Yearly Weather Statistics Table
Stores metrics aggregated by station and year:

- Average max temperature (°C)
- Average min temperature (°C)
- Total precipitation (cm)
- NULL where metrics cannot be computed

This follows best practice: separate **raw** and **processed** layers.

## 3️⃣ ETL / Data Ingestion

The ingestion script performs:

### ✔ Extract
- Load each file in `wx_data/`
- Parse station ID from the filename

### ✔ Transform
- Parse the date string
- Convert `-9999` → NULL
- Ensure numeric fields are valid

### ✔ Load
- Insert rows into the raw observations table
- Skip duplicates using:
  ON CONFLICT DO NOTHING
- Log the following:
  - Start time
  - End time
  - Total records inserted

This makes the pipeline idempotent, clean, and reliable.

## 4️⃣ Data Analysis & Aggregation

For each station and each year:

- Compute average max temperature (°C)
- Compute average min temperature (°C)
- Compute total precipitation (cm)

### Unit conversions:
- Tenths of °C → °C
- Tenths of mm → cm

SQL aggregate functions automatically ignore NULL values.
Aggregated results are stored in the statistics table.

## 5️⃣ REST API (FastAPI)

A production-style API exposes both raw and aggregated datasets.

### 🔹 GET /api/weather
Returns raw weather observations.

Supports:
- Supports filtering by station ID and date
- Supports pagination

Automatically converts:
- Temperatures → °C
- Precipitation → cm

- ### 🔹 GET /api/weather/stats
Returns yearly aggregated statistics.

Supports:
- Supports filtering by station ID and year
- Supports pagination

- ### 🔹 API Documentation
FastAPI exposes Swagger UI at:

/docs

This provides:
- Full endpoint details
- Query parameters
- Response schemas
- JSON examples

- ## 6️⃣ Optional – AWS Deployment Architecture

A cloud-ready architecture for deploying this pipeline:

### Compute
- AWS Lambda or ECS Fargate for hosting the API
- Lambda for running scheduled ingestion jobs

### Storage
- RDS PostgreSQL for raw + aggregated database tables
- S3 for storing and archiving raw weather files

### Orchestration
- EventBridge for scheduling ingestion
- CloudWatch for logs, metrics, and monitoring

This design is scalable, serverless-friendly, and production-ready.

## 🚀 Summary

This project demonstrates an end-to-end data engineering workflow:

- Raw → Cleaned → Modeled → Aggregated → Exposed via API
- Python + SQL + FastAPI
- Clean engineering practices (logging, idempotency, pagination)
- Cloud-ready architecture for real-world deployment

Perfect for a Data Engineering portfolio and for showcasing production-quality skills.
