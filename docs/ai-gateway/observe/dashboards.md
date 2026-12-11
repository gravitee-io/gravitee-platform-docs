---
hidden: true
noIndex: true
description: Use the built-in AI Gateway dashboards to see model tokens, spend, speed, errors, and prompt cache use, and tool usage, by model, provider, team, and caller.
---

# View dashboards

Dashboards show how your AI Gateway is used over time: tokens, spend, speed and errors, and tool calls. They cover calls to models and calls to tools.

<figure><img src="../.gitbook/assets/dashboards.png" alt="Dashboards page listing seven built-in dashboards."><figcaption>The page lists each built-in dashboard.</figcaption></figure>

## Overview

Use this page when you want trends instead of individual calls. The dashboards show how models and tools are used over time. To look at single calls, see [Review activity](activity.md). To see who is spending, see [Review usage](../spend/usage.md).

## Built-in dashboards

The following table lists the built-in dashboards:

<table>
    <thead>
        <tr>
            <th width="320">Dashboard</th>
            <th>What it shows</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Models — Consumption</strong></td>
            <td>Which models AI Gateway serves, how many tokens they consume, through which connection, and for whom.</td>
        </tr>
        <tr>
            <td><strong>Models — Spend &#x26; budgets</strong></td>
            <td>What the AI Gateway spends, on which models and connections, and which teams and callers it is spent for.</td>
        </tr>
        <tr>
            <td><strong>Models — Performance &#x26; reliability</strong></td>
            <td>Response time, time spent at the provider, and errors for each model and connection.</td>
        </tr>
        <tr>
            <td><strong>Models — Prompt cache</strong></td>
            <td>How much of the input the providers' prompt caches serve, and what writing to them costs, for each model, connection, and caller.</td>
        </tr>
        <tr>
            <td><strong>Tools — Usage</strong></td>
            <td>Which tools AI Gateway serves the most, how calls split between tool calls and listings, and who makes them.</td>
        </tr>
        <tr>
            <td><strong>Tools — Performance &#x26; reliability</strong></td>
            <td>How fast and how reliably tools answer: time spent in the tool servers, gateway time, and errors for each tool.</td>
        </tr>
        <tr>
            <td><strong>Tools — Consumers</strong></td>
            <td>Which callers and teams use which tools.</td>
        </tr>
    </tbody>
</table>

## Open a dashboard

1. Click **Observability**.
2. Click **Dashboards**.
3. Click the dashboard that you want.
4. Select a time range. The default is **Last 7 days**.
5. To narrow the data, use the filters of the dashboard. The model dashboards offer filters such as **LLM Model**, **Connection**, **Caller**, and **Aihub team**. The tool dashboards offer a filter for the tool, **MCP Method**, **Caller**, and **Aihub team**.

<figure><img src="../.gitbook/assets/dashboard-consumption.png" alt="Models — Consumption dashboard with key metrics, tokens by model, and tokens by connection."><figcaption>Click a table row to limit the dashboard to that row.</figcaption></figure>

In a table, click a row to limit the whole dashboard to it. For example, click a model to see only that model.

## Read the numbers

Keep the following points in mind:

* A dashboard shows only calls that AI Gateway let in. Calls refused before that, such as calls with a wrong, disabled, or expired key, or from a caller with no access group, aren't counted.
* Model figures and tool figures are never mixed. Each dashboard covers one of them.
* Spend uses the prices of your [connected models](../connect/connected-models.md#change-a-models-name-or-price). A model without prices counts as $0.
* A dashboard doesn't show prompts or responses.

## Verification

To verify that dashboards record your calls, follow these steps:

1. Send a request.
2. Click **Observability**.
3. Click **Dashboards**.
4. Open **Models — Consumption**.
5. Check that the request count and tokens increase after a short delay.

## If a dashboard is empty

Check the following causes:

* The time range has no calls. Select a longer one.
* A filter hides the data. Remove your filters.
* The calls were refused before AI Gateway let the caller in. Check [Activity](activity.md).

## Next steps

Continue with one of the following tasks:

* [Review usage and budgets](../spend/usage.md)
* [See individual calls](activity.md)
