# Setup: Copilot Studio

## 1. Create the agent
1. Go to https://copilotstudio.microsoft.com and choose **Create > New agent**.
2. Name: `Data Engineer Digital Twin`.
3. Paste `copilot-studio/instructions.md` into **Instructions**.

## 2. Add knowledge
Upload these files under **Knowledge**:
- `knowledge/engineering-standards.md`
- `knowledge/environments.md`
- `knowledge/design-patterns.md`
- every file in `skills/`

Start with `build-pipeline.md` and `engineering-standards.md` only. Add the rest once those work well.

## 3. Add tools
- **Databricks:** add the Azure Databricks connector, or an MCP server for Databricks (Databricks managed MCP or a custom MCP server) under **Tools > Add a tool > Model Context Protocol**. Use a service principal with access to the **dev** workspace only.
- **Microsoft Fabric:** add the Fabric connector or MCP server, dev workspace only.
- **Office 365 Outlook** and **Microsoft Teams** connectors for the health check.

## 4. Publish to Teams
**Channels > Microsoft Teams > Turn on**, then open the agent in Teams.

## 5. Schedule the health check
Create a scheduled Power Automate flow (weekdays 8:30 a.m.) that prompts the agent with "Give me my Databricks health status and today's meetings and emails" and posts the reply to Teams.

## 6. Set up failure alerts
Follow `workflows/pipeline-failure-alert.md`.

## 7. Keep teaching it
When the agent gets something wrong, update the instructions, a skill, or a knowledge file. The twin improves as you add your context.
