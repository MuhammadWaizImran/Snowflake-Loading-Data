# Best Practices

- Never hardcode AWS access keys in Snowflake worksheets.
- Prefer Storage Integration over direct access keys.
- Use least-privilege IAM policies.
- Keep raw files in S3 immutable.
- Validate row counts after each load.
- Use file formats for consistent parsing.
- Use separate RAW, STAGE, and FINAL schemas for production workloads.
