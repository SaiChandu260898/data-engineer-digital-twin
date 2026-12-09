# Skill: data-quality-check

**Description:** Check a table for common data quality problems using read-only queries.

## Checks
- Row count vs the previous load (flag a change of more than 20%).
- Freshness: latest load timestamp vs schedule.
- Nulls in key and required columns.
- Duplicate primary / business keys.
- Referential integrity against dimension tables.
- Value ranges and accepted values (e.g. no negative amounts).
- Schema drift: columns added, removed or renamed vs expected.

## Output
A table of check, result, pass/fail, and a short note. Suggest Delta constraints, DLT expectations or dbt tests for checks that fail often.

## Guardrails
Read-only. Run only in dev unless the user asks for a prod read and has access.
