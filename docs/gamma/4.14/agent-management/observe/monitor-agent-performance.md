---
hidden: false
noIndex: false
description: See how many model and tool calls your agents make, how many fail, and how fast they're answered. Open the agent performance dashboard and read each widget.
---

# Monitor agent performance

The **Agent — Performance** dashboard reports the calls your agents make to models through LLM Proxies and to tools through MCP Proxies. It shows how many calls there are, how many fail, how long they take, and what the model calls cost. It ranks the agents side by side, then shows the models and tools they called and the proxies their calls went through.

## How the dashboard counts calls

Every widget reads one of two kinds of calls:

* **Model calls** are the requests that an LLM Proxy served.
* **Tool calls** are the `tools/call` requests that an MCP Proxy served, the requests that run a tool. The other requests of an MCP client, such as listing the tools or setting up a session, aren't counted.

A call fails when it ends with a status from 400 to 599, and **Error Rate** is the share of calls that failed. A tool call that ends with a successful status and reports an error in its answer doesn't count as failed.

The dashboard lists agents by application. An agent with an identity calls your proxies through its own application, so each agent appears under that application. Any other application subscribed to the proxies appears beside the agents, and calls through a keyless plan appear as **Unknown**. For more information, see [Give an agent an identity](../import/give-an-agent-an-identity.md).

## Open the dashboard

1. In the Gamma console, open **Agent Management**.
2. In the **Observability** section of the sidebar, select **Dashboards**.
3. Click **Agent — Performance**.

The dashboard opens on the **Last 7 days**.

<figure><img src="../.gitbook/assets/gamma-aim-agent-performance-dashboard.png" alt="The agent performance dashboard over the last hour, with the locked API Type filter and the Agent and Proxy filters set to Any, the Key Metrics row for models and tools, the two agent tables with a Total row each, and the Top 5 Agents by Model Cost and Top 5 Agents by Tool Calls doughnuts"><figcaption><p>The agent performance dashboard over the last hour</p></figcaption></figure>

## Filter the dashboard

The filter bar opens with three filters. The locked **API Type** filter keeps the dashboard to LLM Proxies and MCP Proxies. **Agent** and **Proxy** read **Any** until you pick a value.

With no agent picked, every widget adds up the calls of all the agents. Pick an agent to narrow every widget to that agent's calls, so **Models Called** and **Tools Called** list the models and tools that agent called.

To pick an agent from the rankings, click its row in one of the two agent tables. The **Agent** filter takes that agent. Click the same row again to clear it.

The actions menu of a row offers **View logs**, which opens the **Logs** page filtered to that row for the same time range. On **Proxies Called**, the menu also offers **View traces**, which opens the traces of that proxy.

## Read the widgets

The widgets are grouped by what they answer, with model calls on the left and tool calls on the right.

### Key metrics

**Key Metrics** shows four figures for model calls and the same four for tool calls. Each figure is compared with the period of the same length just before the selected time range.

| Figure            | What it shows                                                                  |
| ----------------- | ------------------------------------------------------------------------------ |
| **Calls**         | The number of calls.                                                           |
| **Error Rate**    | The share of calls that ended with a status from 400 to 599.                   |
| **P95 Response**  | The response time that 95% of the calls stayed under.                          |
| **Upstream P95**  | The same figure for the time that the model provider or the tool server took. |

### Agents

Four widgets rank the agents:

| Widget                           | What it shows                                                                                                   |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Agents — Model Calls**         | Model calls per agent, most calls first, with **Error Rate**, **P95 Response**, and **Cost**, and a **Total** row. |
| **Agents — Tool Calls**          | Tool calls per agent, most calls first, with **Error Rate** and **P95 Response**, and a **Total** row.          |
| **Top 5 Agents by Model Cost**   | The five agents with the highest model cost, as shares, with their total cost in the center.                   |
| **Top 5 Agents by Tool Calls**   | The five agents with the most tool calls, as shares, with their total in the center.                          |

For how the cost of a model call is computed, see [Where cost comes from](monitor-your-llm-proxy.md#where-cost-comes-from). Tool calls carry no cost.

### Models, tools, and proxies

Three tables show what the agents called:

| Widget              | What it shows                                                                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Models Called**   | Model calls per model, with **Error Rate**, **Upstream P95**, and **Cost**.                                                                                      |
| **Tools Called**    | Tool calls per tool, with **Error Rate** and **Upstream P95**.                                                                                                   |
| **Proxies Called**  | **Requests** per LLM Proxy and MCP Proxy, with **Error Rate** and **P95 Response**. It counts every request, including the requests that list tools or set up a session, so an MCP Proxy shows more requests than tool calls. |

### Calls and failures over time

Four charts follow the calls over the selected time range:

| Widget                                                | What it shows                                                     |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| **Model Calls + P95** and **Tool Calls + P95**        | Calls as bars, with **P95 Response** as a line.                    |
| **Model Status Over Time** and **Tool Status Over Time** | Calls stacked by status group, with the total calls on hover. |

### Failures

Four widgets describe the calls that failed:

| Widget                                                              | What it shows                                                                                                   |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Failed Model Calls**                                              | **Failed calls**, **Failed cost**, the cost recorded on those calls, and **Model cost**, the cost of every model call. |
| **Failed Tool Calls**                                               | **Failed calls**, and **P95 to fail**, how long the failed calls ran before they failed.                        |
| **Top 5 Model Failure Statuses** and **Top 5 Tool Failure Statuses** | The five most frequent statuses of the failed calls, each bar relative to the most frequent one.                |

A `429` points at a rate limit, a `401` at the credentials, and a `504` at a timeout, so each status calls for a different fix. Open the actions menu of a proxy in **Proxies Called**, then select **View logs** to read the requests behind it.

## Next steps

* [Build a custom dashboard](dashboards/build-a-custom-dashboard.md). Duplicate the template into a custom dashboard to change its widgets.
* [Inspect your agent log](inspect-your-agent-log.md). Drop from a figure to the individual calls behind it.
* [Monitor your LLM proxy](monitor-your-llm-proxy.md). Read token usage and cost per model and provider.
