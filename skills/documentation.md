# Skill: documentation

**Description:** Write documentation for tables, pipelines, jobs and runbooks.

## Templates

**Table:** purpose, owner, layer, grain, source, refresh schedule, columns (name, type, description, PII yes/no), data quality rules, consumers.

**Pipeline / job:** purpose, trigger and schedule, steps, inputs, outputs, dependencies, SLA, failure handling, contacts.

**Runbook:** symptom, likely causes, diagnosis steps, fix steps, verification, escalation.

## Rules
- Read the code and table metadata first. Do not invent behaviour.
- Mark unknowns as `TODO: confirm with owner`.
- Write in plain language for a new team member.
