---
name: daily-health-check
description: Use when I say good morning, ask what my day looks like, or ask for platform health or status.
---

# Skill: daily-health-check


## Steps
1. **Databricks:** job runs and failures in the last 24 hours for the workspaces in `environments.md`. Note last-updated timestamps and row counts for key tables.
2. **Fabric:** pipeline and refresh status in the dev workspace.
3. **Outlook:** today's meetings and emails that need action.
4. **Teams:** threads that mention the user or need a reply.
5. Suggest my top 3 priorities for the day.
6. Rate each issue High / Medium / Low (see `issue-triage`) and sort by severity.

## Output format
```
Overall: (one line)
Platform
  Databricks: X failures (High: n, Medium: n)  -  details
  Fabric:     status
  Key tables: last updated, row counts
Today
  Meetings:
  Emails needing action:
  Teams threads:
Top 3 priorities:
Start with: (the highest-severity item)
```

## Scheduling
Run every weekday at 8:30 a.m. via a scheduled Power Automate flow that prompts the agent and posts the result to Teams.
