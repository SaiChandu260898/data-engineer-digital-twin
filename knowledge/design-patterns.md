# Design Patterns

Patterns the agent should prefer.

- **Incremental loads:** use Auto Loader or Change Data Feed for bronze; `MERGE INTO` on business keys for silver.
- **Slowly changing dimensions:** SCD Type 1 by default; SCD Type 2 (`valid_from_ts`, `valid_to_ts`, `is_current`) when history is required.
- **Deduplication:** `ROW_NUMBER() OVER (PARTITION BY <key> ORDER BY <update_ts> DESC) = 1`.
- **Late-arriving data:** reprocess a rolling window (e.g. last 3 days) with partition overwrite.
- **Orchestration:** Databricks Workflows / Fabric pipelines with task dependencies, retries (2) and failure email notifications.
- **Deployment:** Databricks Asset Bundles or Terraform, promoted dev to test to prod through CI/CD.
- **Performance:** partition large tables by date, use liquid clustering or Z-order on filter columns, avoid small files (`OPTIMIZE`).
