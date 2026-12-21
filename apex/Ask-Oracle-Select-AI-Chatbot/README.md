# Ask Oracle Select AI 5.1

Ask Oracle Select AI is an Oracle APEX application that provides a low-code interface to Oracle Select AI on Oracle AI Database and Autonomous AI Database. It brings conversational AI, natural-language-to-SQL (NL2SQL), Retrieval-Augmented Generation (RAG), data visualization, and Select AI agent experiences into one application that you can inspect, customize, govern, and extend.

Release 5.1 introduces a redesigned home experience, configurable Suggested Prompts, expanded Token Usage observability, improved access setup, application branding, APEX embedding, and chart enhancements while retaining the capabilities from Release 5.0. This app is compatible with Oracle APEX 24 and Oracle APEX 26.

## What's new in Release 5.1

- **Redesigned home page and navigation** — a modern home page, compact collapsible sidebar, clearer conversation modes, responsive prompt bar, running/unread chat indicators, and configurable home description.
- **Token Usage dashboard** — analyze input, output, reasoning, cached, prediction, and total tokens by workflow, user, profile, provider, model, agent, and task. Auto-refresh is off by default and can be configured from 1 to 15 minutes.
- **Suggested Prompts** — administrators and developers can create prompt cards for each agent team, NL2SQL profile, or RAG profile. Cards support titles, full prompts, and icons. The first six are shown on New chat and **Show more** expands the rest.
- **First-time workspace access setup** — the first authenticated user can assign administrators, developers, and end users or skip setup and become the initial administrator.
- **Expanded administration controls** — administrators can configure the app name, logo, prompt text, AI information message, home description, Homepage Feature Cards, Suggested Prompt visibility, and response actions.
- **Database-wide Token Usage for administrators** — when the parsing schema has access to `DBA_CLOUD_AI_CONVERSATION_PROMPTS_EXT`, application administrators can review database-wide usage. Without the grant, the dashboard explains the requirement and shows schema-level usage.
- **Visualization improvements** — expanded chart support for NL2SQL and agent responses, plus corrected labels for three-level Sankey charts.
- **Improved response actions** — **Open in editor** is renamed **Code View** and appears last in the response action list. Token Usage controls are consistently available for NL2SQL, RAG, and agent responses when enabled.
- **APEX Embedding** — generate, expand, inspect, and copy the host-region source used to launch Ask Oracle from another APEX application.
- **Conversation and usage cleanup** — deleted parent conversations are excluded from Token Usage, so retained worker-task records are not displayed as **Untitled conversation**.

## Why use Release 5.1?

Release 5.1 makes Ask Oracle easier for new users to understand and easier for administrators to govern. Suggested Prompts provide profile- and agent-specific starting points, the redesigned workspace improves navigation, and Token Usage provides clearer operational visibility across chat, NL2SQL, RAG, and agent workflows.

Teams can use the same application to configure Select AI profiles, manage vector indexes, build sequential or supervisor-led agent teams, control end-user actions, customize branding, embed the chat experience in another APEX application, and review usage and logs.

## Key capabilities

- **Chat** — converse directly with the LLM configured in an AI Profile. For general chat, use the Chat action or clear **Database** in the NL2SQL controls.
- **NL2SQL** — query Oracle AI Database using natural language, inspect generated SQL, explore results, explain SQL, and ask follow-up questions.
- **RAG** — ground responses in trusted indexed content using Retrieval-Augmented Generation and Oracle AI Vector Search, review returned sources, and continue with follow-up questions.
- **Agents and teams** — run Oracle Select AI Agent Framework agents and sequential or supervisor-led teams.
- **Visual Agent Builder** — generate an initial team from natural language, then refine teams, agents, tasks, and tools before validation.
- **Agent Team Map** — inspect routing and relationships among teams, agents, tasks, and tools.
- **Prebuilt agents** — install provided agents and complete their environment-specific credentials, parameters, tools, target resources, and data access.
- **Suggested Prompts** — configure reusable prompt cards per agent team or profile. Selecting a card submits its full prompt.
- **Visualization** — request common and advanced charts, including bar, line, area, pie, donut, scatter, bubble, heatmap, treemap, Sankey, funnel, sunburst, gauge, waterfall, Gantt, network, and Mermaid diagrams when supported by the result shape.
- **Profiles and governance** — create, edit, validate, and reuse AI Profiles; configure defaults, branding, role access, feature cards, Suggested Prompt visibility, and response actions.
- **Usage and logs** — review Token Usage and Agent Logs, filter recorded values, enable optional auto-refresh, and distinguish running or unread conversations.
- **APEX embedding** — add the Ask Oracle launcher to another APEX application using the included JavaScript, CSS, and generated Static Content region source.

## Screenshots

### Redesigned home page and Suggested Prompts

![Ask Oracle 5.1 home page with Suggested Prompt cards](../../images/ask-oracle-5-1-homepage-suggested-prompts.png)

### Suggested Prompts configuration

![Suggested Prompts settings for an agent team](../../images/ask-oracle-5-1-suggested-prompts-settings.png)

### Token Usage dashboard

![Token Usage dashboard with filters, auto-refresh, totals, and workflow chart](../../images/ask-oracle-5-1-token-usage-dashboard.png)

### Application branding

![Admin Settings with application identity, home description, logo, and preview](../../images/ask-oracle-5-1-admin-settings-branding.png)

## Repository contents

| Path | Purpose |
| --- | --- |
| `ADB-AskOracle-SelectAI-Chatbot-2026-12-21.sql` | Dated Oracle APEX application export for Ask Oracle Select AI Release 5.1. It includes the refreshed About page, supporting objects, and was generated with Oracle APEX 26.1.6. |
| `ask_oracle_chat_widget.js` | Optional JavaScript launcher for embedding Ask Oracle in another APEX application. |
| `ask_oracle_chat_widget.css` | Optional styling for the embedded launcher. |
| `../../images/ask-oracle-5-1-*.png` | Shared screenshots used by this README. Store these files in the repository's `apex/images` directory. |
| `README.md` | GitHub release overview, setup guidance, and troubleshooting notes. |
| `README.html` | Browser-friendly local preview of this README. |

## Prerequisites and compatibility

Use a supported Oracle AI Database or Autonomous AI Database deployment where Oracle APEX and Oracle Select AI are available. Confirm NL2SQL, RAG, and Agent Framework availability for the target database release in the [Select AI and Select AI Agent Capability Matrix](https://docs.oracle.com/en/database/oracle/oracle-database/26/saicm/).

The application code is compatible with Oracle APEX 24 and Oracle APEX 26. The bundled export was generated with **Oracle APEX 26.1.6** and can be imported into APEX 26.1.6 or later. Oracle APEX does not allow an application export created on a newer release to be imported into an earlier release. For APEX 24, use an export generated from a compatible APEX 24 environment.

### App installation prerequisites

### Base application permissions

Replace `<APP_INSTALL_SCHEMA>` with the schema used to install and run the application:

```sql
grant execute on dbms_cloud to <APP_INSTALL_SCHEMA>;
grant execute on dbms_cloud_ai to <APP_INSTALL_SCHEMA>;
```

The install schema also needs an AI provider credential, access to the provider endpoint, quota to create the supporting objects, and privileges on the schemas and objects used by NL2SQL.

### Optional feature permissions

Grant only the permissions required for enabled features:

```sql
-- Required for Select AI Agent Framework and prebuilt agents
grant execute on dbms_cloud_ai_agent to <APP_INSTALL_SCHEMA>;

-- Optional database-wide Token Usage for application administrators
grant select on dba_cloud_ai_conversation_prompts_ext to <APP_INSTALL_SCHEMA>;
```

Without the optional DBA-view grant, administrators see schema-level usage from `USER_CLOUD_AI_CONVERSATION_PROMPTS_EXT`. Developers and end users do not receive database-wide access through the application role.

### Minimum setup: Chat and NL2SQL

- An APEX workspace and parsing schema.
- A Select AI provider credential, supported model, and AI Profile that the parsing schema can use.
- Direct access to the tables and views configured for NL2SQL.

### Optional setup: RAG

- A RAG AI Profile and trusted content indexed through Select AI or the Ask Oracle interface.
- An Oracle AI Vector Search vector index created for that RAG configuration.
- Required embedding provider, document source, pipeline, and network access.

### Optional setup: Agent Framework and prebuilt agents

- Oracle Select AI Agent Framework available in the target database release.
- Direct `EXECUTE` access to `DBMS_CLOUD_AI_AGENT`.
- An enabled agent team selected in the application.
- Environment-specific credentials, parameters, tools, target resources, and data access for each agent.

**Safety note:** Test the application, profiles, RAG indexes, and agent teams in a non-production environment first. Apply least privilege to the parsing schema and to every credential, tool, and data source.

## Installation

1. Download or clone this repository and locate `ADB-AskOracle-SelectAI-Chatbot-2026-12-21.sql`.
2. Sign in to the target Oracle APEX workspace as an administrator or developer with permission to import applications.
3. Open **App Builder**, select **Import**, choose the SQL export, and complete the import wizard.
4. Select the fresh parsing schema and install the included supporting objects.
5. Configure the authentication scheme and provision the accounts that can sign in.
6. Open **Security Attributes → Session State Protection → Expire Bookmarks** to reset the application's checksum salt. This invalidates bookmarked URLs that contain older checksums.
7. Run the application and complete the initial workspace access setup.

### Upgrade note for Release 5.0.x

The Release 5.1 supporting-object installer is intended for a fresh parsing schema. No in-place Release 5.0.x-to-5.1 migration script is included. Back up the existing application and schema, install Release 5.1 in a fresh schema, manually move supported profile and agent definition files, and validate every enabled workflow before cutover.

Running the installer over an existing schema can recreate local conversation, pin, timing, agent UI configuration, visualization log, performance log, and share-URL tables. Retain the old environment until the Release 5.1 deployment is accepted.

## Configuration

Configure the application before making it available to end users:

- **Workspace access:** Assign administrators, developers, and end users. If initial setup is skipped, the signed-in user becomes the first administrator.
- **AI Profiles:** Create or select profiles for Chat, NL2SQL, RAG, and agents. Validate the credential, model, and provider settings.
- **Conversation defaults:** Choose the default conversation mode, NL2SQL profile, RAG profile, and optional agent team.
- **RAG:** Select the RAG profile, vector index, and retrieval settings, then load and index trusted content.
- **Agents:** Build or refine teams, agents, tasks, and tools; validate the team before making it available to users.
- **Suggested Prompts:** Add titles, full prompts, and icons for an agent team or profile. Administrators control visibility; developers can manage prompt content.
- **Branding:** Configure the app name, logo, prompt title, placeholder, home description, and AI information message.
- **Governance:** Configure Homepage Feature Cards and response actions such as Token Usage, Code View, exports, deletion, timer, and agent reasoning.
- **Token Usage:** Grant the optional DBA view if administrators require database-wide metrics. Auto-refresh is off by default and returns to off after a page reload.
- **APEX Embedding:** Configure allowed host application IDs and the Ask Oracle URL, upload the included widget files to the host app, and use the narrowest **Security Attributes → Browser Security → Embed in Frames** option that permits the intended host.

## Quick start and validation

After configuration, verify every enabled capability with a prompt appropriate for your data:

| Capability | Example validation |
| --- | --- |
| Chat | Clear **Database** or choose Chat, then ask a general question supported by the configured model. |
| NL2SQL | Ask a question about a table the parsing schema can query, then review **Show SQL**, **Explore**, or **Explain**. |
| RAG | Ask a question answered by indexed content, inspect the returned sources, and ask a follow-up question. |
| Agents | Select an agent team and ask it to complete a task that uses its configured tools. |
| Suggested Prompts | Open New chat, select a prompt card, and confirm that its full prompt is submitted. Use **Show more** when more than six prompts exist. |
| Token Usage | Run a workflow, open Token Usage, apply two Recorded values, and test manual refresh and optional auto-refresh. Multiple Recorded values are ORed; the other filters are applied with them. |
| APEX Embedding | Open the host application and confirm that the launcher opens Ask Oracle and completes authentication. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| APEX rejects the import | The bundled export requires APEX 26.1.6 or later. For APEX 24, use an export generated by a compatible APEX 24 environment. |
| No AI Profile is available | Create or grant access to a Select AI Profile for the parsing schema, then select it in the application defaults. |
| Provider, credential, or model error | Verify the provider credential, model availability, network policy, and profile configuration. |
| NL2SQL cannot query data | Verify object grants and confirm the profile contains the intended schemas, tables, and views. |
| General chat unexpectedly queries data | Clear **Database** in the NL2SQL controls or choose the Chat action. |
| RAG returns no relevant results | Confirm the profile, embedding model, vector index, indexed content, and retrieval settings. |
| Agent mode is unavailable or fails | Confirm Agent Framework support, the direct package grant, a validated team, and complete tool/resource configuration. |
| Token Usage is empty | Reset filters, check the date range and time zone, and confirm that the provider/database recorded token counts. |
| An administrator sees the database-wide warning | Grant direct `SELECT` access on `DBA_CLOUD_AI_CONVERSATION_PROMPTS_EXT` to the parsing schema. |
| A button, prompt card, or feature card is missing | Review Admin Settings, role assignments, Suggested Prompt visibility, Homepage Feature Cards, and response-action controls. |
| Embedded chat does not open | Check the allowed host app ID, widget files, generated HTML, target URL, authentication, Content Security Policy, and **Embed in Frames** setting. |

## Resources

- [Select AI for Oracle Autonomous AI Database](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/select-ai.html)
- [Oracle AI Database Select AI User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/)
- [Manage AI Profiles](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/manage-ai-profiles.html)
- [Select AI Agent Framework](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/select-ai-agent1.html)
- [Select AI and Select AI Agent Capability Matrix](https://docs.oracle.com/en/database/oracle/oracle-database/26/saicm/)
- [Oracle APEX](https://apex.oracle.com/)

## License

Copyright (c) 2026 Oracle and/or its affiliates.

Licensed under the Universal Permissive License (UPL), Version 1.0.
