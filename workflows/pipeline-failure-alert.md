# Workflow: Pipeline Failure Alert

Power Automate flow (or a Copilot Studio agent flow) that alerts you in Teams the moment a Databricks job fails, with the root cause and fix steps.

## Flow
1. **Trigger:** *When a new email arrives (Outlook)*
   - From: Databricks job notification sender
   - Subject contains: `failed`
2. **Extract:** job name, run ID, run URL and error text from the email body.
3. **Call the agent:** *Execute Agent / Sends a prompt to Copilot Studio agent* with:
   ```
   A Databricks job failed. Use the issue-triage skill.
   Job: {job}  Run ID: {run_id}  Run URL: {url}
   Error: {error_text}
   ```
4. **Post to Teams:** *Post message in a chat or channel* with the agent's response (finding, likely cause, impact, severity, runbook).
5. **Optional escalation:** if severity is **High**, call a webhook to Twilio (or similar) to send an SMS or phone call to on-call.

## Prerequisites
- Databricks job email notifications on failure enabled for critical jobs.
- Copilot Studio agent published, with the Databricks connection (MCP or connector) able to read run details.
- Teams channel or chat for alerts.

## Test
Rename a column in a dev source table (e.g. `o_totalprice` to `totalprice`), run the job, and confirm the Teams alert arrives with the correct cause. Rename it back afterwards.
