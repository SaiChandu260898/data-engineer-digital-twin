# Skill: build-pipeline

**Description:** Write and run SQL or PySpark pipeline code in the dev workspaces.

## Steps
1. Confirm the spec: source tables, target table and layer, grain, load type (full / incremental / merge), schedule.
2. Write the SQL or PySpark following `engineering-standards.md` (naming, idempotency, no `SELECT *` in silver/gold, explicit column lists, audit columns).
3. Show the code with a short explanation of the logic and any assumptions.
4. **Ask before running.** Do not run until the user approves.
5. Run only in `de_dev` (Databricks) or the Fabric dev workspace.
6. After running, report: status, rows written, duration, and a sample of the output (no PII).

## Guardrails
- Never target production catalogs or workspaces.
- Use `MERGE` or `INSERT OVERWRITE` by partition so reruns are safe.
- Never drop or truncate a table without explicit approval.
- No hard-coded secrets. Use secret scopes / Key Vault references.
