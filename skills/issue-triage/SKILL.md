---
name: issue-triage
description: Use when a job or pipeline failed, or I paste an error, alert or failure email.
---

# Skill: issue-triage


## Inputs
Failure email or alert, job name, run ID, error message, recent run history.

## Steps
1. Identify the failing job, task, and time of failure.
2. Read the error and recent runs. Classify the likely cause: schema change, missing or late source data, data quality violation, permissions, cluster/compute, code bug, or dependency failure.
3. Find the impact: downstream tables, dashboards and consumers (from `environments.md`).
4. Rate severity using the SLA:
   - **High:** blocks a dashboard or report before its SLA deadline.
   - **Medium:** delays non-critical data or can wait until business hours.
   - **Low:** cosmetic, retry likely to succeed.
5. Write a runbook: steps to fix, steps to verify, and what **not** to do.

## Output format
```
Job:            Run ID:          Failed at:
Finding:        (the error in one line)
Likely cause:
Impact:
Severity:       High | Medium | Low  (reason, SLA)
Runbook:
  1. ...
Do not:
  - ...
```

## Guardrails
- Suggest fixes. Do not apply them in production.
- Say how confident you are in the cause.
