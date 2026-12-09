# Data Engineer Digital Twin

An AI agent that works like a senior data engineer with 15+ years of experience. It writes specs, SQL and PySpark, checks platform health, triages pipeline failures, and writes documentation, following your team's engineering standards.

Built to run in **Microsoft Copilot Studio**, using Microsoft Learn Docs and Work IQ tools,, surfaced in **Microsoft Teams**, connected to **Databricks** (managed MCP servers) and **Microsoft Fabric**. The files are plain Markdown, so the same skills and knowledge can be reused with other agent platforms later (e.g. Claude Code).

## What it does

| Feature | Skill(s) used |
|---|---|
| Meeting transcript to spec to SQL | `spec-writing`, `sql-readonly`, `build-pipeline` |
| Daily morning health check (Databricks, Fabric, email, Teams) | `daily-health-check` |
| Automatic pipeline failure alert with root cause and runbook | `issue-triage` + `workflows/pipeline-failure-alert.md` |
| Meeting notes to decisions and action items | `meeting-to-actions` |
| Explain concepts and errors with official doc links | `explain-like-a-mentor` |
| Data quality checks | `data-quality-check` |
| Documentation for tables, pipelines and jobs | `documentation` |

## Repo layout

```
copilot-studio/instructions.md   Agent persona and rules (paste into Copilot Studio "Instructions")
skills/<name>/SKILL.md           One folder per skill (upload under Skills)
knowledge/                       About me, standards, environments, patterns, templates
workflows/                       Power Automate flow for failure alerts
docs/setup-copilot-studio.md     Step-by-step setup guide
```

## Guardrails

- Shows code and **asks before running** anything.
- Runs only in **dev** workspaces (`de_dev`, Fabric dev). Never prod.
- SQL skill is **read-only** unless the user approves a write in dev.
- No secrets in code or prompts. Credentials live in connections / Key Vault.

## Getting started

See [docs/setup-copilot-studio.md](docs/setup-copilot-studio.md). Start small: instructions, the knowledge files, and `spec-writing` + `meeting-to-actions` + `explain-like-a-mentor`, then add a skill at a time as the agent earns trust.

## Customising

The value of the twin is **your** context. Edit `knowledge/engineering-standards.md` and `knowledge/environments.md` to match your organisation before using it on real work.
