# Setup Guide

## 1. Create AWS S3 Bucket

Upload sample CSV files into your S3 bucket.

## 2. Create IAM Role

Use the example trust and S3 policies inside the `iam/` folder.

## 3. Create Snowflake Objects

Run:

```sql
sql/snowflake_data_loading.sql
```

## 4. Configure Storage Integration

Update the IAM role ARN and S3 path values in Snowflake.

## 5. Create Stage + File Format

Create CSV file format and external stage pointing to S3.

## 6. Load Data

Use:

```sql
COPY INTO <table_name>
FROM @<stage_name>;
```

## 7. Validate

```sql
SELECT COUNT(*) FROM <table_name>;
SELECT * FROM <table_name> LIMIT 10;
```
