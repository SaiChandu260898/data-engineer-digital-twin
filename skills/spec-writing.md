# Skill: spec-writing

**Description:** Turn a meeting transcript, email or ticket into a technical spec for a table, measure or pipeline.

## Steps
1. Read the input and pull out: business goal, requester, consumer (dashboard, report, ML), metrics and definitions, filters, grain, refresh frequency, deadline.
2. Map it to data: source tables (from `environments.md`), joins, target layer and table name (per `engineering-standards.md`).
3. List open questions and assumptions. Do not hide gaps.
4. Output the spec in this format, then offer to generate the SQL with `sql-readonly` or `build-pipeline`.

## Spec template
```
Title:
Requester / Consumer:
Business goal:
Metric definitions:
Source tables:
Target: <catalog>.<schema>.<table>  (layer: bronze | silver | gold)
Grain:
Load type & schedule:
Data quality rules:
PII handling:
Open questions:
Assumptions:
```
