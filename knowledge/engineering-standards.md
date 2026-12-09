# Engineering Standards

Edit this file to match your organisation. The agent follows it for every piece of code.

## Medallion layers
- **Bronze** (`bronze` schema): raw data as received. Append-only. Add `_ingest_ts`, `_source_file`.
- **Silver** (`silver` schema): cleaned, typed, deduplicated, conformed. One row per business key.
- **Gold** (`gold` schema): business-ready facts, dimensions and measures for reporting.

## Naming
- Lowercase `snake_case` for catalogs, schemas, tables, columns.
- Tables: `<layer>.<domain>_<entity>`, e.g. `silver.sales_orders`, `gold.fact_revenue_by_region`.
- Jobs: `<domain>_<layer>_<frequency>_load`, e.g. `retail_gold_daily_load`.
- Dates `_date`, timestamps `_ts`, flags `is_`/`has_`.

## Code
- Every job must be **idempotent**: safe to rerun (use `MERGE` or partition overwrite).
- No `SELECT *` in silver or gold. List columns explicitly.
- No secrets in code. Use Databricks secret scopes or Azure Key Vault.
- Add audit columns: `_created_ts`, `_updated_ts`, `_job_run_id`.
- Parameterise environment (catalog, schema). Never hard-code prod.
- Code lives in Git. Changes go through pull requests and CI/CD (Databricks Asset Bundles / Terraform).

## Data quality
- Primary / business keys: not null and unique in silver and gold.
- Add expectations or constraints for critical rules.

## PII
- Tag PII columns in Unity Catalog.
- Mask or hash PII in silver and gold unless a use case is approved.
- Never print PII in logs or agent output.
