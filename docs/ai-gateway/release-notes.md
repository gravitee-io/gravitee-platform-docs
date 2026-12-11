---
hidden: true
noIndex: true
description: What the AI Gateway launch adds across connecting models, access, spend, guardrails, routing, and observability. Browse the new features.
---

# Release Notes

## Release Date: December 16, 2026

## Highlights

* **Test**: Chat with your models in the console, as the user or agent that a key belongs to, and see what AI Gateway did with each call.
* **Connect**: Offer the models of your providers from one endpoint, give an app one model name that stands for an ordered list of models, and serve the tools of your Model Context Protocol (MCP) servers from one MCP endpoint.
* **Control**: Give users, agents, and teams the models and tools that they need with access groups, and give each person and agent an API key that expires on a schedule you choose.
* **Spend**: Set a budget that limits what an account, a team, or a caller spends, and get a webhook alert before a budget runs out. AI Gateway refuses the calls of a caller that is over budget.
* **Guardrails**: Block or redact content in prompts and responses.
* **Routing**: Send requests to a model other than the one that the app asked for, based on who calls, which model they ask for, or what the message says.
* **Observe**: Review activity, dashboards, traces, and decisions for your calls.

## New features

### Get started

AI Gateway adds the following at launch:

* **Quickstart**: Send your first request through AI Gateway. See [Send your first request](get-started/quickstart.md).
* **Coding agents**: Follow a guide to route Claude Code, Cursor, or Codex through AI Gateway. See [Connect an app](get-started/connect-an-app.md).

### Test

AI Gateway adds the following at launch:

* **Playground**: Send a prompt to a model with an access key. The result shows what AI Gateway checked, which model answered, and what the call cost. You can copy the request as code.

#### Try models in the Playground

* See [Try models in the Playground](test/playground.md).

### Connect

AI Gateway adds the following at launch:

* **Connected models**: Add your account at a model provider, and offer its models to your callers. Callers send requests to the `/chat/completions`, `/responses`, and `/messages` paths. Your provider API key stays in AI Gateway.
* **Virtual models**: Give an app one model name that stands for an ordered list of models.
* **System models**: Add the models that AI Gateway asks when a routing strategy or guardrail reads the content of a message.
* **MCP servers and toolsets**: Connect your MCP servers, and group their tools into toolsets.

#### Manage connected models

* The **Connected models** page lists every model that you offer.
* See [Manage connected models](connect/connected-models.md).

#### Manage virtual models

* A virtual model is one name that stands for an ordered list of models.
* See [Manage virtual models](connect/virtual-models.md).

#### Manage system models

* Add the models that routing strategies and guardrails ask about a message.
* See [Manage system models](connect/system-models.md).

#### Manage MCP servers and toolsets

* Connect your MCP servers to AI Gateway, and group their tools into toolsets.
* See [Manage MCP servers](connect/mcp-servers.md) and [Manage toolsets](connect/toolsets.md).

### Control

AI Gateway adds the following at launch:

* **Access groups**: Choose the models and tools that users, agents, and teams use.
* **Users, agents, and teams**: Add the people and bots that call AI Gateway, and group them into teams that share access and a budget.
* **API keys**: Create API keys for people and agents. Each key expires after 30 days, 90 days, a year, or on a date that you choose.
* **Caller authentication**: Callers send their key in the `Authorization`, `x-api-key`, or `X-Gravitee-Api-Key` header.

#### Manage access

* Create access groups, add users and agents, and group them into teams.
* See [Manage access groups](control/access-groups.md), [Manage users and agents](control/users-and-agents.md), and [Manage teams](control/teams.md).

#### Manage API keys

* Create, review, and revoke the API keys of your callers.
* See [Manage API keys](control/api-keys.md).

### Spend

AI Gateway adds the following at launch:

* **Budgets**: Limit what an account, a team, or a caller spends. AI Gateway refuses the calls of a caller that is over budget.
* **Usage**: Review what your callers spend.
* **Alerts**: Send a message to a webhook when a budget crosses a threshold.

#### Set budgets

* Set a spending limit for your account, a team, or a caller.
* See [Set budgets](spend/budgets.md).

#### Review usage and alerts

* See [Review usage](spend/usage.md) and [Configure budget alerts](spend/alerts.md).

### Guardrails

AI Gateway adds the following at launch:

* **Guardrails**: Create guardrails that block or redact content before it goes further.

#### Manage guardrails

* See [Manage guardrails](guardrails/guardrails.md).

### Routing

AI Gateway adds the following at launch:

* **Routing strategies**: Send requests to a model other than the one that the app asked for, by who calls, which model they ask for, or what the message says.

#### Manage routing strategies

* See [Manage routing strategies](routing/routing-strategies.md).

### Observe

AI Gateway adds the following at launch:

* **Activity, dashboards, traces, and decisions**: Review the calls that pass through AI Gateway, and what guardrails and routing strategies did to them.

#### Review activity

* See [Review activity](observe/activity.md), [View dashboards](observe/dashboards.md), [Review traces](observe/traces.md), and [Review decisions](observe/decisions.md).

### Settings

AI Gateway adds the following at launch:

* **Settings**: Change the path that your apps call, keep the model catalog current, set provider timeouts, set how long keys live, and turn tracing on or off.

#### Configure settings

* See [Configure AI Gateway settings](settings/settings.md).
