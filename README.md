# Data Engineer Digital Twin

![Microsoft Copilot Studio](https://img.shields.io/badge/Microsoft_Copilot_Studio-AI_Agent-0078D4?logo=microsoft&logoColor=white)
![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-MCP-FF3621?logo=databricks&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-Lakehouse-117865?logo=microsoft&logoColor=white)
![Microsoft Teams](https://img.shields.io/badge/Microsoft_Teams-Surface-6264A7?logo=microsoftteams&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

An AI agent that works like a senior data engineer. It turns meetings into specs, writes SQL and PySpark, checks platform health every morning, triages pipeline failures with a runbook, and writes documentation, all while following your team's engineering standards.

It runs in **Microsoft Copilot Studio**, is used from **Microsoft Teams**, and connects to **Azure Databricks** (managed MCP servers) and **Microsoft Fabric**. Skills and knowledge are plain Markdown, so the same agent can move to other platforms (for example Claude Code) without a rewrite.

## Architecture

```mermaid
flowchart LR
    U[Data engineer in Teams] --> A[Copilot Studio agent<br/>instructions + guardrails]
    A --> S[Skills<br/>spec, SQL, pipelines, triage, docs]
    A --> K[Knowledge<br/>standards, environments, patterns]
    A --> T[Tools]
    T --> DB[(Azure Databricks<br/>Unity Catalog via MCP)]
    T --> F[(Microsoft Fabric)]
    T --> L[Microsoft Learn Docs]
    T --> W[Work IQ<br/>email, meetings, Teams]
    E[Databricks job failure email] --> P[Power Automate flow]
    P --> A
    A --> R[Root cause + runbook posted to Teams]
```

## Features

| Capability | Skill(s) |
|---|---|
| Meeting transcript to spec to SQL | `spec-writing`, `sql-readonly`, `build-pipeline` |
| Daily morning health check across Databricks, Fabric, email and Teams | `daily-health-check` |
| Automatic pipeline failure alert with root cause and runbook | `issue-triage` + `workflows/pipeline-failure-alert.md` |
| Meeting notes to decisions and action items | `meeting-to-actions` |
| Concept and error explanations with official doc links | `explain-like-a-mentor` |
| Data quality checks: row counts, duplicates, nulls, freshness | `data-quality-check` |
| Documentation for tables, pipelines and jobs | `documentation` |

## Guardrails

Safety is built into the agent's instructions, not left to the model:

- **Human in the loop:** shows code and asks before running anything.
- **Dev only:** runs only in dev workspaces (`de_dev`, Fabric dev). Never in production.
- **Read-only by default:** the SQL skill writes only after explicit approval, and only in dev.
- **No secrets:** credentials live in connections and Azure Key Vault, never in code or prompts.

## Repository layout

```
copilot-studio/instructions.md   Agent persona and rules (pasted into Copilot Studio "Instructions")
skills/<name>/SKILL.md           One folder per skill
knowledge/                       About me, engineering standards, environments, design patterns, templates
workflows/                       Power Automate flow for failure alerts
docs/setup-copilot-studio.md     Step-by-step setup guide
```

## Getting started

1. Follow [docs/setup-copilot-studio.md](docs/setup-copilot-studio.md) (about 1 to 2 hours, no coding for the basic agent).
2. Start small: the instructions, the knowledge files, and `spec-writing`, `meeting-to-actions` and `explain-like-a-mentor`.
3. Add one skill at a time as the agent earns trust.

## Customising

The twin is only as good as its context. Before using it on real work, edit `knowledge/engineering-standards.md` and `knowledge/environments.md` to match your organisation.

## Tech stack

Microsoft Copilot Studio · Microsoft Teams · Azure Databricks · Unity Catalog · Microsoft Fabric · Power Automate · Azure Key Vault · SQL · PySpark

## Author

**Sai Chandu Shivalingari**, Data and Cloud Platform Engineer (Azure, Databricks, Terraform).
[LinkedIn](https://www.linkedin.com/in/chandu-s-data-engineer/) · [GitHub](https://github.com/SaiChandu260898)

## License

[MIT](LICENSE)
