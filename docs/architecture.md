# Architecture

## Data Loading Flow

```text
Local CSV Files
      ↓
Amazon S3 Bucket
      ↓
Snowflake Storage Integration
      ↓
External Stage
      ↓
COPY INTO
      ↓
Snowflake Warehouse Table
      ↓
SQL Analytics
```

## Core Concepts

- S3 stores raw CSV files.
- IAM role grants Snowflake controlled access.
- Snowflake Storage Integration connects Snowflake to AWS securely.
- External Stage points to S3.
- File Format defines CSV parsing.
- `COPY INTO` loads data into Snowflake tables.
