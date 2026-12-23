---
description: >-
  New features in each AI Gateway release, listed newest first by month. Browse
  the release notes for the changes that affect you.
noIndex: false
---

# Release Notes

This section contains an overview of the new features in AI Gateway's releases. AI Gateway isn't versioned, so each release is listed by the date it became available.

## December 2026

<details>

<summary>16th December</summary>

AI Gateway launches with the following features.

**Test**

* **Playground**: Chat with your models in the console, as the user or agent that a key belongs to. The result shows what AI Gateway checked, which model answered, and what the call cost. You can copy the request as code. See [Try models in the Playground](test/playground.md).

**Connect**

* **Connected models**: Add your account at a model provider, and offer its models to your callers from one endpoint. Callers send requests to the `/chat/completions`, `/responses`, and `/messages` paths. Your provider API key stays in AI Gateway. See [Connect models](connect/connected-models.md).
* **Virtual models**: Give an app one model name that stands for an ordered list of models. See [Create virtual models](connect/virtual-models.md).
* **System models**: Add the models that AI Gateway asks when a routing strategy or guardrail reads the content of a message. See [Add system models](connect/system-models.md).
* **MCP servers and toolsets**: Connect your Model Context Protocol (MCP) servers, serve their tools from one MCP endpoint, and group the tools into toolsets. See [Register MCP servers](connect/mcp-servers.md) and [Group tools into toolsets](connect/toolsets.md).

**Control**

* **Access groups**: Choose the models and tools that users, agents, and teams use. See [Set up access groups](control/access-groups.md).
* **Users, agents, and teams**: Add the people and bots that call AI Gateway, and group them into teams that share access and a budget. See [Add users and agents](control/users-and-agents.md) and [Organize teams](control/teams.md).
* **API keys**: Create API keys for people and agents. Each key expires after 30 days, 90 days, a year, or on a date that you choose. Callers send their key in the `Authorization`, `x-api-key`, or `X-Gravitee-Api-Key` header. See [Issue API keys](control/api-keys.md).

**Spend**

* **Budgets**: Limit what an account, a team, or a caller spends. AI Gateway refuses the calls of a caller that is over budget. See [Set budgets](spend/budgets.md).
* **Usage**: Review what your callers spend. See [Review usage](spend/usage.md).
* **Alerts**: Send a message to a webhook when a budget crosses a threshold. See [Configure budget alerts](spend/alerts.md).

**Guardrails**

* **Guardrails**: Block or redact content in prompts and responses before it goes further. See [Set up guardrails](guardrails/guardrails.md).

**Routing**

* **Routing strategies**: Send requests to a model other than the one that the app asked for, by who calls, which model they ask for, or what the message says. See [Define routing strategies](routing/routing-strategies.md).

**Observe**

* **Activity, dashboards, traces, and decisions**: Review the calls that pass through AI Gateway, and what guardrails and routing strategies did to them. See [Review activity](observe/activity.md), [View dashboards](observe/dashboards.md), [Review traces](observe/traces.md), and [Review decisions](observe/decisions.md).

**Settings**

* **Settings**: Change the path that your apps call, keep the model catalog current, set provider timeouts, set how long keys live, and turn tracing on or off. See [Configure AI Gateway settings](settings/settings.md).

**Get started**

* **Quickstart**: Send your first request through AI Gateway. See [Send your first request](get-started/quickstart.md).

</details>
