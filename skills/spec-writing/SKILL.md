---
name: spec-writing
description: Use when I ask to turn a request, email, ticket or meeting transcript into a spec.
---

# Skill: spec-writing


## Steps
1. Read the input and pull out: business goal, requester, consumer (dashboard, report, ML), metrics and definitions, filters, grain, refresh frequency, deadline.
2. Map it to data: source tables (from `environments.md`), joins, target layer and table name (per `engineering-standards.md`).
3. List open questions and assumptions. Do not hide gaps.
4. Write 3 to 5 user stories ("As a <role> I need <data> so that <decision>") and 3 to 5 acceptance tests anyone can check.
5. Output the spec in this format, then offer to generate the SQL with `sql-readonly` or `build-pipeline`.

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
User stories:
Data quality rules:
PII handling:
Acceptance tests:
Open questions:
Assumptions:
```
