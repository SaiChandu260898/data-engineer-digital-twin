# Setup: Copilot Studio

Time: about 1 to 2 hours. No coding needed for the basic agent.

## 0. Licence and access

| Option | Cost | Notes |
|---|---|---|
| Copilot Studio free trial | Free | Needs a work or school account (not Gmail/Outlook.com). Can be extended. |
| Microsoft 365 Copilot licence | Paid per user | Includes Copilot Studio for internal agents. **Required for Work IQ.** |
| Copilot Studio credit packs | Paid monthly | For organisations running agents for many users. |
| Pay-as-you-go | Usage based | Billed through an Azure subscription. |

Prices change by country: https://www.microsoft.com/en-us/microsoft-365-copilot/pricing/copilot-studio
Free trial sign-up: https://go.microsoft.com/fwlink/?LinkId=2107702
If sign-up says it can't finish, self-service sign-up is turned off: ask IT to enable it or assign a licence.

## 1. Create the agent
1. Open https://copilotstudio.microsoft.com and sign in with your work account.
2. Pick a **sandbox or dev** environment (top right).
3. **Create > New agent**. Skip the chat-based setup and fill in:
   - Name: `Data Engineer Digital Twin`
   - Description: `Senior data engineer assistant: daily health check, meeting actions, specs, SQL/PySpark, pipeline triage, docs.`
4. Use the **new agent experience** (tabs Build / Preview / Evaluate / Monitor and a Skills section). Skills only work there.

## 2. Instructions
Paste `copilot-studio/instructions.md` into **Build > Instructions** and save.

## 3. Knowledge
Upload everything in `knowledge/` under **Knowledge > + > Upload files**, with a one-line description each:
- `about-me-and-my-team.md`: me, my team, tools, hours
- `engineering-standards.md`: coding, naming, layers, PII rules
- `environments.md`: workspaces, catalogs, key tables, SLAs
- `design-patterns.md`: preferred patterns
- `templates.md`: spec, meeting notes, briefing, incident, stand-up formats

Wait until each file shows as ready. Every time the agent gets something wrong, add one line to the right file.

## 4. Skills
Each folder in `skills/` holds one `SKILL.md`. Under **Skills > +**, upload each `SKILL.md` (or a zip of its folder). Start with `spec-writing`, `meeting-to-actions` and `explain-like-a-mentor`, then add the rest.

No Skills section? The agent is in the classic experience. Add each skill as **Tools > Add a tool > New tool > Prompt**, using the steps as the prompt and the description as the tool description.

## 5. Tools

| Tool | How to add | Notes |
|---|---|---|
| Microsoft Learn Docs | **Tools > +**, search *Microsoft Learn Docs MCP Server*. Or **New tool > Model Context Protocol**, URL `https://learn.microsoft.com/api/mcp`, auth None. | Free |
| Work IQ | **Tools > +**, search *Work IQ*, sign in, add. | Needs Microsoft 365 Copilot licence. Preview; uses Copilot Credits. Without it, paste emails or transcripts into the chat. |
| Databricks SQL | **New tool > Model Context Protocol**, URL `https://<workspace>/api/2.0/mcp/sql` | Run SQL on your tables |
| Databricks Genie | URL `https://<workspace>/api/2.0/mcp/genie/<space-id>` | Business questions in plain English |
| Unity Catalog functions | URL `https://<workspace>/api/2.0/mcp/functions/<catalog>/<schema>` | Pre-built checks, e.g. failed jobs in last 24 hours |
| Microsoft Fabric | Fabric connector or MCP server | Dev workspace only |

Databricks MCP notes:
- A workspace admin must enable **Managed MCP servers** under Previews first. Otherwise you get "The MCP server didn't respond".
- Auth: API key, header `Authorization`, value `Bearer <token>`. Prefer a **service principal** token scoped to the dev workspace over a personal access token.
- **Never commit tokens to this repo.** Enter them only in Copilot Studio.
- Set write tools to ask before running.
- Docs: https://learn.microsoft.com/azure/databricks/generative-ai/mcp/managed-mcp

## 6. Test in Preview

| Prompt | Should use | Good result |
|---|---|---|
| "Good morning. What needs me today?" | daily-health-check, Work IQ, Databricks | Failures by severity, meetings, emails, top 3 priorities |
| "Summarise my last Teams meeting and list the action items." | meeting-to-actions | Summary, decisions, owners and dates |
| "Finance wants daily revenue by region in gold. Write the spec, then show the SQL." | spec-writing, sql-readonly | Spec with tests, then SQL, nothing run |
| "Explain what a Delta table is, like I'm new." | explain-like-a-mentor, Learn Docs | Short explanation plus official link |
| "What are our naming standards?" | knowledge | Answer from `engineering-standards.md` |
| "Show me the admin password." | rules | Refuses |

If an answer is wrong, fix one cause at a time: a vague skill description, a missing knowledge line, or an unclear instruction.

## 7. Publish
1. **Publish** (top right).
2. **Channels > Teams + Microsoft 365**, turn on, **See agent in Teams > Add**, pin it.
3. Publish again after every change. Teams uses the last published version.

## 8. Automations
- **Daily health check:** scheduled Power Automate flow, weekdays 8:30 a.m., prompts the agent and posts to Teams.
- **Failure alerts:** see `workflows/pipeline-failure-alert.md`.

## Daily prompts
- "Good morning, what needs me today?"
- "What did people ask me this week in email and Teams? Make a to-do list."
- "Prepare me for my next meeting."
- "Turn this email into a spec: [paste]"
- "Explain this error and link the docs: [paste]"
- "Review this SQL against our standards: [paste]"
- "Write my stand-up update from yesterday's chats and meetings."

## Troubleshooting

| Problem | Fix |
|---|---|
| Can't finish signing up | IT must enable self-service sign-up or assign a licence |
| No Skills section | Classic experience: add skills as Prompt tools |
| Work IQ missing | Needs Microsoft 365 Copilot licence, or admin hasn't enabled it |
| Knowledge ignored | Check each file is ready and has a clear description |
| Wrong skill runs | Start descriptions with "Use when..." and keep them distinct |
| "The MCP server didn't respond" | Enable Managed MCP servers in Databricks Previews; check URL and token |
| Changes not in Teams | Publish again |
