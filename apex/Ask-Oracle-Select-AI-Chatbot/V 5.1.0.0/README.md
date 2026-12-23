# Ask Oracle Select AI 5.1

Ask Oracle Select AI is an Oracle APEX application that provides a low-code interface to Oracle Select AI on Oracle AI Database and Autonomous AI Database. It brings conversational AI, natural-language-to-SQL (NL2SQL), Retrieval-Augmented Generation (RAG), data visualization, and Select AI agent experiences into one application that you can inspect, customize, govern, and extend.

Release 5.1 introduces a redesigned home experience, configurable Suggested Prompts, expanded Token Usage observability, improved access setup, application branding, APEX embedding, and chart enhancements while retaining the capabilities from Release 5.0.

**Oracle APEX compatibility: 24 and 26.**

## What's new in Release 5.1

- **Redesigned home page and navigation** — a modern home page, compact collapsible sidebar, clearer conversation modes, responsive prompt bar, running/unread chat indicators, and configurable home description.
- **Token Usage dashboard** — analyze input, output, reasoning, cached, prediction, and total tokens by workflow, user, profile, provider, model, agent, and task. Auto-refresh is off by default and can be configured from 1 to 15 minutes.
- **Suggested Prompts** — administrators and developers can create prompt cards for each agent team, NL2SQL profile, or RAG profile. Cards support titles, full prompts, and icons. The first six are shown on New chat and **Show more** expands the rest.
- **First-time workspace access setup** — the first authenticated user can assign administrators, developers, and end users or skip setup and become the initial administrator.
- **Expanded administration controls** — administrators can configure the app name, logo, prompt text, AI information message, home description, Homepage Feature Cards, Suggested Prompt visibility, and response actions.
- **Schema selection in Token Usage** — the installed app schema is selected by default without a privilege warning. Administrators can choose another schema or **All schemas**, which appears at the top of the dropdown. If the required DBA-view grant is missing, an information popup provides the exact grant statement and **Copy SQL** while preserving the previous filters and results.
- **Visualization improvements** — expanded chart support for NL2SQL and agent responses, plus corrected labels for three-level Sankey charts.
- **Improved response actions** — **Open in editor** is renamed **Code View** and appears last in the response action list. Token Usage controls are consistently available for NL2SQL, RAG, and agent responses when enabled.
- **Generated follow-up prompts** — optionally generate three context-aware next questions with a topic-specific heading and rounded cards. Questions focus on the answer's data or content. The answer renders first; suggestions load afterward, appear only in the active conversation, and submit when clicked. New chat clears earlier suggestions.
- **Clearer NL2SQL result handling** — display **No SQL generated**, **No rows found**, or a readable SQL execution error when appropriate. These responses do not generate follow-up suggestions.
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
- **APEX embedding** — add the Ask Oracle launcher to another APEX application using generated Static Content region source. The launcher assets are included in the application export.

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

The `V 5.1.0.0` release directory contains:

| File | Purpose |
| --- | --- |
| `ADB-AskOracle-SelectAI-Chatbot-2026-12-21.sql` | Oracle APEX application export for Release 5.1, including supporting database objects, callbacks, static assets, and the APEX Embedding launcher. Generated with Oracle APEX 26.1.6. |
| `README.md` | Release overview, screenshots, installation guidance, and troubleshooting. |

Screenshots are stored in the shared `apex/images` directory and referenced relative to this versioned README.

## Prerequisites and compatibility

Use a supported Oracle AI Database or Autonomous AI Database deployment where Oracle APEX and Oracle Select AI are available. Confirm NL2SQL, RAG, and Agent Framework availability for the target database release in the [Select AI and Select AI Agent Capability Matrix](https://docs.oracle.com/en/database/oracle/oracle-database/26/saicm/).

Ask Oracle Select AI 5.1 is compatible with **Oracle APEX 24 and Oracle APEX 26**. Use an application export compatible with the APEX version installed in the target workspace. The bundled SQL export was generated with **Oracle APEX 26.1.6**; an APEX 24 installation needs an export generated for a compatible APEX 24 environment.

### App installation prerequisites

Choose an APEX workspace and a new or existing parsing schema with the permissions needed for the features you will use.

#### Base application permissions

Replace `<APP_INSTALL_SCHEMA>` with the schema used to install and run the application:

```sql
grant execute on dbms_cloud to <APP_INSTALL_SCHEMA>;
grant execute on dbms_cloud_ai to <APP_INSTALL_SCHEMA>;
```

The install schema also needs an AI provider credential, access to the provider endpoint, quota to create the supporting objects, and privileges on the schemas and objects used by NL2SQL.

#### Optional feature permissions

Grant only the permissions required for enabled features:

```sql
-- Required for Select AI Agent Framework and prebuilt agents
grant execute on dbms_cloud_ai_agent to <APP_INSTALL_SCHEMA>;

-- Optional database-wide Token Usage for application administrators
grant select on dba_cloud_ai_conversation_prompts_ext to <APP_INSTALL_SCHEMA>;
```

The Token Usage dashboard initially reads the installed app schema through `USER_CLOUD_AI_CONVERSATION_PROMPTS_EXT`. Selecting another schema or **All schemas** requires an application administrator and direct `SELECT` access to `DBA_CLOUD_AI_CONVERSATION_PROMPTS_EXT` for the parsing schema. Without that grant, the selection opens an information popup with the exact statement to run as database `ADMIN`; it does not change the previous selection or results. Developers remain limited to app-schema usage, and end users do not receive dashboard access.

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
4. Select a new or existing parsing schema and install the included supporting objects. Existing application tables and their rows are retained; missing objects and supported column migrations are applied as described below.
5. Configure the authentication scheme and provision the accounts that can sign in.
6. Open **Security Attributes → Session State Protection → Expire Bookmarks** to reset the application's checksum salt. This invalidates bookmarked URLs that contain older checksums.
7. Run the application and complete the initial workspace access setup.

### Existing-schema installation and updates

The application can be imported into an existing schema. Packages and procedures in `app_install_code.sql` use `CREATE OR REPLACE`.

The supporting-object installer creates tables only when they are missing. If these tables already exist, their data is retained:

| Table | Existing data retained |
| --- | --- |
| `CONVERSATION_TIME` | Conversation timings and agent-conversation links. |
| `ASK_ORACLE_AUTO_VISUAL_LOG` | Generated visualization payloads and logs. |
| `SELECTAI_AGENT_CONFIG` | Stored agent configuration entries. |
| `ASK_ORACLE_BACKEND_PERF_LOG` | Backend performance measurements. |
| `ADB_CHAT_PROMPTS` | Locally stored prompts and responses. |
| `PIN_CONVERSATIONS` | Pinned-conversation records. |
| `ASK_ORACLE_NL2SQL_SHARE_URLS` | Generated SQL share-URL records. |

Existing `APP_CONFIG`, `ASK_ORACLE_DATA_CATALOG_MAP`, `ASK_ORACLE_APP_LOGO`, `ASK_ORACLE_CONVERSATIONS`, `AO_TOKEN_MODEL_SNAPSHOT`, `ASK_ORACLE_FOLLOWUP_PROMPTS`, and `ASK_ORACLE_SUGGESTED_PROMPTS` tables are also retained. Missing configuration defaults are inserted without overwriting current settings.

Column changes use explicit, data-preserving migrations. The current installer adds missing agent-link, visualization, performance, and SQL share-link fields, adds `SOURCE_PROMPT_ID` to the token snapshot table if needed, and widens supported `VARCHAR2` columns without shrinking wider definitions or changing their character-length semantics. Existing identities, primary keys, and grants remain in place. Share-URL indexes are created only when needed, so rerunning the installer does not attempt to recreate them.

The installer does not drop or truncate existing app tables. Future changes that need a different column type or another incompatible schema change require a specific migration rather than automatic table recreation. Packages and procedures continue to use `CREATE OR REPLACE`.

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
- **Follow-up prompts:** Enable or disable generated next-question cards under Admin Settings → Functionality.
- **Token Usage:** The app schema is the default. Administrators can select another schema or **All schemas** after the optional DBA-view grant is available. Auto-refresh is off by default and returns to off after a page reload.
- **APEX Embedding:** Configure allowed host application IDs and the Ask Oracle URL, then copy the generated host-region source from Admin Settings. Launcher assets are included in the application export. Use the narrowest **Security Attributes → Browser Security → Embed in Frames** option that permits the intended host.

## Quick start and validation

After configuration, verify every enabled capability with a prompt appropriate for your data:

| Capability | Example validation |
| --- | --- |
| Chat | Clear **Database** or choose Chat, then ask a general question supported by the configured model. |
| NL2SQL | Ask a question about a table the parsing schema can query, then review **Show SQL**, **Explore**, or **Explain**. |
| RAG | Ask a question answered by indexed content, inspect the returned sources, and ask a follow-up question. |
| Agents | Select an agent team and ask it to complete a task that uses its configured tools. |
| Suggested Prompts | Open New chat, select a prompt card, and confirm that its full prompt is submitted. Use **Show more** when more than six prompts exist. |
| Token Usage | Confirm the app schema is selected without a warning. Test another schema or **All schemas** and the grant popup when access is missing. Apply two Recorded values and test refresh. Recorded values match any selection within the other filters. |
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
| Selecting another schema or All schemas opens an access popup | Copy the displayed grant statement and run it as database `ADMIN` to grant direct `SELECT` access on `DBA_CLOUD_AI_CONVERSATION_PROMPTS_EXT` to the app's parsing schema. Select the schema again afterward. |
| A button, prompt card, or feature card is missing | Review Admin Settings, role assignments, Suggested Prompt visibility, Homepage Feature Cards, and response-action controls. |
| Embedded chat does not open | Check the allowed host app ID, generated host-region source, target URL, authentication, Content Security Policy, and **Embed in Frames** setting. |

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
