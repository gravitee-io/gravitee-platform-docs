---
hidden: true
noIndex: true
description: Use the built-in AI Hub dashboards to see model tokens, spend, speed, errors, and prompt cache use, and tool usage, by model, provider, team, and caller.
---

# View dashboards

Dashboards show how your hub is used over time: tokens, spend, speed and errors, and tool calls. They cover calls to models and calls to tools.

<figure><img src="../.gitbook/assets/dashboards.png" alt="Dashboards page listing seven built-in dashboards."><figcaption>The page lists each built-in dashboard.</figcaption></figure>

## Overview

* **Outcome.** You see how models and tools are used over time.
* **Use this when.** You want trends instead of individual calls.
* **Not covered here.** For related tasks, see [Review activity](activity.md "mention") and [Review usage](../manage-spend/usage.md "mention").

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
            <td>Which models are used, how many tokens they consume, through which connection, and for whom.</td>
        </tr>
        <tr>
            <td><strong>Models — Spend &#x26; budgets</strong></td>
            <td>What the hub spends, on which models and connections, and which teams and callers it is spent for.</td>
        </tr>
        <tr>
            <td><strong>Models — Performance &#x26; reliability</strong></td>
            <td>Response time, time spent at the provider, and errors for each model and connection.</td>
        </tr>
        <tr>
            <td><strong>Models — Prompt cache</strong></td>
            <td>How much of the input the provider's prompt cache serves, and what writing to it costs.</td>
        </tr>
        <tr>
            <td><strong>Tools — Usage</strong></td>
            <td>Which tools are used the most, and who makes the calls.</td>
        </tr>
        <tr>
            <td><strong>Tools — Performance &#x26; reliability</strong></td>
            <td>Time spent in tool servers, and errors for each tool.</td>
        </tr>
        <tr>
            <td><strong>Tools — Consumers</strong></td>
            <td>Which callers and teams use which tools.</td>
        </tr>
    </tbody>
</table>

## Open a dashboard

1. Click **Dashboards**.
2. Click the dashboard that you want.
3. Select a time range. The default is **Last 7 days**.
4. To narrow the data, use the filters, such as **LLM Model**, **Connection**, or **Caller**.

<figure><img src="../.gitbook/assets/dashboard-consumption.png" alt="Models — Consumption dashboard with key metrics, tokens by model, and tokens by connection."><figcaption>Click a table row to limit the dashboard to that row.</figcaption></figure>

In a table, click a row to limit the whole dashboard to it. For example, click a model to see only that model.

## Read the numbers

Keep the following points in mind:

* A dashboard shows only calls that AI Hub let in. Calls refused before that, such as calls with a wrong or expired key, aren't counted.
* Spend uses the prices of your [connected models](../add-models/connected-models.md#change-a-models-name-or-price "mention"). A model without prices counts as $0.
* A dashboard doesn't show prompts or responses.

## Verification

To verify that dashboards record your calls, follow these steps:

1. Send a request.
2. Open **Models — Consumption**.
3. Check that the request count and tokens increase after a short delay.

## If a dashboard is empty

Check the following causes:

* The time range has no calls. Select a longer one.
* A filter hides the data. Remove your filters.
* The calls were refused before AI Hub let the caller in. Check [Activity](activity.md "mention").

## Next steps

* [Review usage and budgets](../manage-spend/usage.md "mention")
* [See individual calls](activity.md "mention")
