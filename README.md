<div align="center">

```
███████╗███╗   ██╗ ██████╗ ██╗    ██╗███████╗██╗      █████╗ ██╗  ██╗███████╗
██╔════╝████╗  ██║██╔═══██╗██║    ██║██╔════╝██║     ██╔══██╗██║ ██╔╝██╔════╝
███████╗██╔██╗ ██║██║   ██║██║ █╗ ██║█████╗  ██║     ███████║█████╔╝ █████╗  
╚════██║██║╚██╗██║██║   ██║██║███╗██║██╔══╝  ██║     ██╔══██║██╔═██╗ ██╔══╝  
███████║██║ ╚████║╚██████╔╝╚███╔███╔╝██║     ███████╗██║  ██║██║  ██╗███████╗
╚══════╝╚═╝  ╚═══╝ ╚═════╝  ╚══╝╚══╝ ╚═╝     ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝
```

# ❄️ Loading Data into Snowflake Warehouse
### S3 → IAM → Storage Integration → External Stage → COPY INTO → Snowflake

<img src="docs/diagrams/architecture.png" alt="Snowflake Architecture" width="100%"/>

[![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Warehouse-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)](https://snowflake.com)
[![Amazon S3](https://img.shields.io/badge/Amazon%20S3-Cloud%20Storage-569A31?style=for-the-badge&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![AWS IAM](https://img.shields.io/badge/AWS%20IAM-Security-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/iam/)
[![SQL](https://img.shields.io/badge/SQL-Data%20Loading-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)](https://docs.snowflake.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **A clean, production-style project for loading CSV data from AWS S3 into Snowflake.**
> Raw files enter S3. Clean data lands in Snowflake. Everything in between is secure, repeatable, and documented.

</div>

---

## 📐 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA LOADING FLOW                            │
│                                                                     │
│   ┌──────────┐     ┌──────────┐     ┌──────────────────────────┐  │
│   │ CSV Files│────▶│Amazon S3 │────▶│  IAM Role + Trust Policy  │  │
│   └──────────┘     └──────────┘     └────────────┬─────────────┘  │
│                                                   │                 │
│                                      ┌────────────▼─────────────┐  │
│                                      │  Storage Integration     │  │
│                                      └────────────┬─────────────┘  │
│                                                   │                 │
│                                      ┌────────────▼─────────────┐  │
│                                      │    External Stage        │  │
│                                      └────────────┬─────────────┘  │
│                                                   │                 │
│                                      ┌────────────▼─────────────┐  │
│                                      │   COPY INTO Command      │  │
│                                      └────────────┬─────────────┘  │
│                                                   │                 │
│                                      ┌────────────▼─────────────┐  │
│                                      │  Snowflake Warehouse     │  │
│                                      │  Table (Analytics Ready) │  │
│                                      └──────────────────────────┘  │
│                                                                     │
│  🔒 No Public Keys   |   🔑 IAM Role-Based   |   ❄️ Snowflake SF   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
Loading-Data-to-Snowflake-Warehouse/
│
├── 🗄️  sql/
│   └── snowflake_data_loading.sql     ← Full SQL workflow (stage → load → validate)
│
├── 📊 data/
│   └── sample/
│       ├── TSLA.csv                   ← Sample stock data
│       ├── TSLAmodified.csv           ← Modified version for update testing
│       ├── customer_detail.csv        ← Customer records
│       └── new_TSLA.csv               ← Incremental load sample
│
├── 🔐 iam/
│   ├── s3-policy.example.json         ← S3 access policy (no real keys!)
│   └── trust-policy.example.json      ← Snowflake trust relationship
│
├── 📚 docs/
│   ├── architecture.md
│   ├── setup-guide.md
│   ├── best-practices.md
│   └── diagrams/
│       ├── flow.png
│       └── architecture.png
│
├── ⚙️  .github/workflows/
│   └── sql-check.yml                  ← CI/CD lint check on SQL files
│
├── .gitignore                         ← Never commit credentials!
└── README.md                          ← You are here
```

---

## ☁️ AWS & Snowflake Services Used

| Service | Role | Why This Service? |
|---------|------|-------------------|
| **Amazon S3** | Raw CSV file storage | Durable, cheap, Snowflake-native staging |
| **AWS IAM** | Role-based access control | No static keys — trust-policy delegation |
| **Snowflake Warehouse** | Compute for loading + querying | Scales independently from storage |
| **Storage Integration** | Secure S3 ↔ Snowflake link | No AWS credentials stored in Snowflake |
| **External Stage** | Points Snowflake at S3 path | Decouples storage location from SQL |
| **File Format Object** | CSV parsing config | Reusable, version-controlled format |
| **COPY INTO** | Bulk load command | Fastest way to load files into Snowflake |

---

## ⚡ Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/YOUR_USERNAME/Loading-Data-to-Snowflake-Warehouse.git
cd Loading-Data-to-Snowflake-Warehouse

# 2. Upload CSV files to your S3 bucket
aws s3 cp data/sample/ s3://your-bucket-name/raw-data/ --recursive

# 3. Open Snowflake — run the full SQL file
# Snowflake UI → Worksheets → Open file → sql/snowflake_data_loading.sql

# 4. Validate the load
# SELECT COUNT(*) FROM target_table;
```

---

## 🧱 Prerequisites

| Requirement | Detail |
|---|---|
| AWS Account | With IAM admin access |
| AWS CLI | v2.x configured (`aws configure`) |
| Snowflake Account | Any edition (trial works fine) |
| AWS Region | `us-east-1` recommended |

---

## 📋 Step-by-Step Implementation

### Step 1 — Upload Data to S3

```bash
BUCKET="your-snowflake-bucket"

# Create folder structure
aws s3api put-object --bucket $BUCKET --key raw-data/
aws s3api put-object --bucket $BUCKET --key processed/

# Upload sample CSVs
aws s3 sync data/sample/ s3://$BUCKET/raw-data/
```

---

### Step 2 — Create IAM Role for Snowflake

**Console:** IAM → Roles → Create Role

```
Trusted entity : Another AWS Account
Account ID     : (Snowflake's AWS account — found after creating Storage Integration)
External ID    : (Provided by Snowflake after integration is created)

Attach policy  : iam/s3-policy.example.json
Role name      : snowflake-s3-access-role
```

> ⚠️ **You must create the Storage Integration first (Step 3), then come back to update the trust policy with the values Snowflake gives you.**

---

### Step 3 — Create Snowflake Storage Integration

Open Snowflake Worksheet and run:

```sql
-- Must run as ACCOUNTADMIN
CREATE OR REPLACE STORAGE INTEGRATION s3_integration
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::YOUR_ACCOUNT_ID:role/snowflake-s3-access-role'
  STORAGE_ALLOWED_LOCATIONS = ('s3://your-bucket-name/raw-data/');

-- Get values to update your IAM trust policy
DESC INTEGRATION s3_integration;
-- Copy: STORAGE_AWS_IAM_USER_ARN and STORAGE_AWS_EXTERNAL_ID
-- Paste these into iam/trust-policy.example.json and update the IAM role
```

---

### Step 4 — Create External Stage

```sql
CREATE OR REPLACE STAGE my_s3_stage
  STORAGE_INTEGRATION = s3_integration
  URL = 's3://your-bucket-name/raw-data/'
  FILE_FORMAT = (TYPE = CSV, FIELD_OPTIONALLY_ENCLOSED_BY = '"', SKIP_HEADER = 1);

-- Verify: list files visible from Snowflake
LIST @my_s3_stage;
```

---

### Step 5 — Create Target Table

```sql
CREATE OR REPLACE TABLE public.stock_data (
    symbol          VARCHAR(10),
    trade_date      DATE,
    open_price      DECIMAL(10,2),
    high_price      DECIMAL(10,2),
    low_price       DECIMAL(10,2),
    close_price     DECIMAL(10,2),
    volume          BIGINT,
    load_timestamp  TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
);
```

---

### Step 6 — Load Data with COPY INTO

```sql
-- Load all files from stage
COPY INTO public.stock_data
FROM @my_s3_stage
PATTERN = '.*TSLA.*\.csv'
ON_ERROR = 'CONTINUE';

-- Check load history
SELECT * FROM information_schema.load_history
WHERE table_name = 'STOCK_DATA'
ORDER BY last_load_time DESC;
```

---

### Step 7 — Validate

```sql
-- Row count check
SELECT COUNT(*) AS total_rows FROM public.stock_data;

-- Sample rows
SELECT * FROM public.stock_data LIMIT 10;

-- Check for nulls
SELECT
  SUM(CASE WHEN symbol IS NULL THEN 1 ELSE 0 END)      AS null_symbols,
  SUM(CASE WHEN close_price IS NULL THEN 1 ELSE 0 END)  AS null_prices
FROM public.stock_data;

-- Basic analytics
SELECT
  symbol,
  MIN(close_price)  AS min_close,
  MAX(close_price)  AS max_close,
  AVG(close_price)  AS avg_close,
  COUNT(*)          AS trading_days
FROM public.stock_data
GROUP BY symbol;
```

---

## 🔐 Security Notes

```
Internet
   │
   │  ✗ No static AWS keys anywhere in this repo
   │
[IAM Role]
   └── Trust Policy → Snowflake's AWS Account + External ID
          └── S3 Policy → GetObject, ListBucket on specific bucket only

Snowflake:
   Storage Integration → references IAM Role ARN (no key/secret stored)
   External Stage      → uses Storage Integration (no credentials in SQL)

Git:
   .gitignore          → *.json excluded from iam/ (examples only)
   No secrets committed anywhere
```

---

## 🐛 Troubleshooting

| Error | Root Cause | Fix |
|---|---|---|
| `Failed to access S3` | Trust policy not updated with Snowflake values | Run `DESC INTEGRATION` and update IAM trust policy |
| `Stage does not exist` | Stage created in wrong schema | Prefix with schema: `@mydb.myschema.my_s3_stage` |
| `No files found matching pattern` | Wrong S3 path or pattern | Run `LIST @stage` to see what Snowflake can see |
| `COPY skipped rows` | CSV header mismatch or extra columns | Check `COPY INTO` result — `rows_loaded` vs `rows_parsed` |
| `Access Denied` | IAM role missing `s3:GetObject` | Attach the correct S3 policy from `iam/` folder |
| `Integration already exists` | Duplicate name | Use `CREATE OR REPLACE STORAGE INTEGRATION` |

---

## 🚀 Future Enhancements

- [ ] Add **Snowpipe** for automatic file ingestion on S3 PUT events
- [ ] Add **RAW / STAGE / FINAL** schema layers
- [ ] Add **dbt** transformation layer on top of raw tables
- [ ] Add **data quality checks** with Snowflake constraints
- [ ] Add **Terraform** to automate IAM + S3 bucket creation
- [ ] Connect **Power BI or QuickSight** for dashboards

---

## 💰 Cost Management

```bash
# Snowflake — suspend warehouse when not in use (stops compute billing)
ALTER WAREHOUSE my_warehouse SUSPEND;

# AWS — delete S3 objects when project is done
aws s3 rm s3://your-bucket-name --recursive
aws s3 rb s3://your-bucket-name

# IAM — delete role when done
aws iam delete-role --role-name snowflake-s3-access-role
```

> 💡 Snowflake Trial gives $400 free credits. Suspend your warehouse after each session to make them last.

---

## 👤 Author

**Waiz Imran** — Cloud Data Engineer | Snowflake · AWS · SQL · Data Warehousing

[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/YOUR_USERNAME)

---

<div align="center">

*Built for clean, secure, warehouse-ready data loading ❄️*

<br>

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 120" width="100%">
  <defs>
    <linearGradient id="wg" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%"   stop-color="#29B5E8" stop-opacity="0.9"/>
      <stop offset="50%"  stop-color="#569A31" stop-opacity="0.7"/>
      <stop offset="100%" stop-color="#29B5E8" stop-opacity="0.9"/>
    </linearGradient>
    <linearGradient id="wg2" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%"   stop-color="#569A31" stop-opacity="0.5"/>
      <stop offset="50%"  stop-color="#29B5E8" stop-opacity="0.4"/>
      <stop offset="100%" stop-color="#569A31" stop-opacity="0.5"/>
    </linearGradient>
  </defs>

  <!-- Wave 1 -->
  <path fill="url(#wg)" opacity="0.8">
    <animate attributeName="d" dur="6s" repeatCount="indefinite"
      values="
        M0,40 C240,80 480,0 720,40 C960,80 1200,0 1440,40 L1440,120 L0,120 Z;
        M0,60 C240,20 480,80 720,60 C960,20 1200,80 1440,60 L1440,120 L0,120 Z;
        M0,40 C240,80 480,0 720,40 C960,80 1200,0 1440,40 L1440,120 L0,120 Z
      "/>
  </path>

  <!-- Wave 2 -->
  <path fill="url(#wg2)" opacity="0.6">
    <animate attributeName="d" dur="8s" repeatCount="indefinite"
      values="
        M0,60 C360,20 720,80 1080,50 C1260,35 1380,65 1440,60 L1440,120 L0,120 Z;
        M0,50 C360,80 720,20 1080,60 C1260,75 1380,35 1440,50 L1440,120 L0,120 Z;
        M0,60 C360,20 720,80 1080,50 C1260,35 1380,65 1440,60 L1440,120 L0,120 Z
      "/>
  </path>

  <!-- Wave 3 -->
  <path fill="#29B5E8" opacity="0.3">
    <animate attributeName="d" dur="5s" repeatCount="indefinite"
      values="
        M0,80 C480,40 960,100 1440,70 L1440,120 L0,120 Z;
        M0,70 C480,100 960,40 1440,80 L1440,120 L0,120 Z;
        M0,80 C480,40 960,100 1440,70 L1440,120 L0,120 Z
      "/>
  </path>
</svg>

</div>