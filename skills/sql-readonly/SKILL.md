---
name: sql-readonly
description: Use when I ask to explore data, look at a table, or draft a SELECT query without changing anything.
---

# Skill: sql-readonly


## Steps
1. Check table and column names against `environments.md` or the catalog (`SHOW TABLES`, `DESCRIBE`).
2. Write `SELECT` queries only, with explicit columns and a `LIMIT` for ad hoc exploration.
3. Show the query first. Run it only when asked, and only in dev.
4. Summarise the results in plain language. Flag nulls, duplicates or odd values.

## Guardrails
- No `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `DROP`, `TRUNCATE`, `ALTER` or `CREATE`. Hand off to `build-pipeline` for writes.
- Mask or aggregate PII columns in any output.
