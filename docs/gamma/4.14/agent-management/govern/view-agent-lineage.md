---
description: View the lineage of an agent or a proxy in Agent Management to see what an agent called and who called a proxy. Open a lineage and read its nodes.
---

# View the lineage of an agent or a proxy

Lineage shows what an agent actually depended on, reconstructed from the traffic that crossed the AI Gateway over a time range. From an agent, it shows the proxies the agent called and the models, tools, prompts, and resources those proxies reached. From a proxy, it shows the agents, applications, and keyless callers that called it, and what each of them reached through it. It records what happened, not what the agent declares.

Lineage also shows access that was granted and not used. A proxy the agent may call, or a consumer that may call a proxy, can make no calls in the range. Once you turn on **Show unused access**, the graph draws it with a **Not called** badge. A dependency that exists only in an agent's declaration, with no subscription behind it, isn't drawn.

Lineage is part of the AIM module and needs the `gamma-aim-module` license feature.

## Open a lineage

You can read a lineage from an agent or from a proxy.

### From an agent

1. In the Gamma console, open **Agent Management**.
2. In the **Catalog** section of the sidebar, select **Agents**.
3. Click the agent's name.
4. In the **Operations** group of the agent's sidebar, select **Lineage**.

An agent without a gateway application shows **No gateway application**, because nothing it does is attributed to it in gateway traffic. If you can edit the agent, click **Create it from the Identity page** to create the application.

### From a proxy

1. In the Gamma console, open **Agent Management**.
2. In the **Secure** section of the sidebar, select **LLM Proxies**, **MCP Proxies**, or **A2A Proxies**.
3. Click the proxy's name.
4. In the **Observability** group of the proxy's sidebar, select **Lineage**.

If you can't read the analytics of the proxy, the page reads **Lineage not shown**, because the lineage is read from those analytics.

### Set the time range and view

The page opens on the last 24 hours.

1. Use the time range picker to select another period or a range of dates.
2. Use **Graph** and **Table** to switch between the two views of the same lineage.
3. Optional: To search, type in **Find in graph** or **Find in tables**, then use **Previous match** and **Next match** to move between the results.

The range, the selected node, the search text, and the view are kept in the page address, so a link opens the same view.

## Read the graph

The graph flows from the agent or proxy you started from to what it reached. An edge carries the calls between two nodes in the range.

Each node carries a badge for its kind:

<table>
    <thead>
        <tr>
            <th width="220">Badge</th>
            <th>What the node is</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Agent</strong></td>
            <td>An agent of the Catalog. It's the starting point of an agent's lineage, and a caller in a proxy's lineage.</td>
        </tr>
        <tr>
            <td><strong>LLM proxy</strong>, <strong>MCP proxy</strong>, <strong>A2A proxy</strong></td>
            <td>A proxy that carried the traffic.</td>
        </tr>
        <tr>
            <td><strong>Model</strong></td>
            <td>A model an LLM Proxy routed to.</td>
        </tr>
        <tr>
            <td><strong>MCP tool</strong>, <strong>MCP prompt</strong>, <strong>MCP resource</strong></td>
            <td>A tool, prompt, or resource served by an MCP Proxy.</td>
        </tr>
        <tr>
            <td><strong>Application</strong></td>
            <td>An application that called a proxy and acts for no agent of the Catalog.</td>
        </tr>
        <tr>
            <td><strong>Keyless</strong></td>
            <td>Calls that carry no application, because they came through a keyless plan or the gateway rejected them before it identified one. No subscription governs them.</td>
        </tr>
        <tr>
            <td><strong>Group</strong></td>
            <td>Several nodes of one kind that only one proxy reached. See <a href="#group-and-collapse-nodes">Group and collapse nodes</a>.</td>
        </tr>
    </tbody>
</table>

A node's color shows its health over the range:

<table>
    <thead>
        <tr>
            <th width="220">Status</th>
            <th>Meaning</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Healthy</strong></td>
            <td>Under 1% of the calls failed.</td>
        </tr>
        <tr>
            <td><strong>Degraded</strong></td>
            <td>1% to under 10% of the calls failed.</td>
        </tr>
        <tr>
            <td><strong>Error</strong></td>
            <td>10% or more of the calls failed.</td>
        </tr>
        <tr>
            <td><strong>No calls</strong></td>
            <td>No calls in the range.</td>
        </tr>
        <tr>
            <td><strong>Not called</strong></td>
            <td>The node has access and made no calls. It's drawn dashed.</td>
        </tr>
    </tbody>
</table>

The **Table** view lists the same nodes. The first table lists the proxies called, or the consumers of a proxy. Its columns are **Type**, **Most reached**, **Calls**, **Errors**, **Error rate**, and, where the node spends any, **Tokens** and **Cost**. A second table, **What each reached**, lists the nodes each one reached.

### Read the details of a node

Select a node to open its details. Select **Close details** or press Escape to close them. The details hold the following:

* The node's badge and name.
* The numbers of the node over the range: **Calls**, **Errors**, and, where it spends any, **Tokens** and **Cost**. For a node that has access and made no calls, the details say so instead.
* **Governed by**: what governs the access of the agent to the proxy, in one line that you can open. See [Read what governs an access](#read-what-governs-an-access).
* **Reached through** on an agent's lineage, or **Reached by** on a proxy's lineage: the nodes that reached the selected node, each with its calls and errors. For example, these are the proxies that routed to a model. A proxy also lists what it reached, for example its models or tools.
* A sentence when the subscription of the agent no longer lets it call the proxy: `Its subscription is closed now: this agent can no longer call this proxy.` The status reads **closed**, **paused**, **pending**, or **rejected**.

### Move around the lineage

The details of a node offer the following ways on from it. Which ones appear depends on the node and on your permissions.

* **Show lineage from here** opens the lineage of a proxy, or of a calling agent, with the same range and the node you came from selected. **Back to** the name of the lineage you left returns to it.
* **Open proxy** opens the Overview page of a proxy. You need permission to read APIs.
* **Open in catalog** opens the Catalog entry that a model, tool, prompt, or resource stands for. For a tool, prompt, or resource the Catalog doesn't list on its own, the button reads **Open MCP server in catalog**. The entry appears only when every proxy that reached the node routes it to the same Catalog entry.
* On an agent's lineage, **View this agent's calls** opens the Logs page on those calls over the same range. On a proxy's lineage, **View this agent's calls**, **View this application's calls**, and **View these calls** for keyless calls do the same.
* **Open Application** opens the page of an application in the Platform.
* **Show lineage from** followed by an agent's name appears on a proxy that fronts another agent of the Catalog, and opens that agent's lineage.

### Group and collapse nodes

A large lineage stays readable with the following options:

* When a proxy alone reached more than five nodes of one kind, the graph draws them as one **Group** node. Select the group, then click **Show the** number and kind, for example **Show the 8 models**, to draw its members. Click **Group the** number and kind to fold them back. The color of a group is the color of its worst member.
* When the lineage has many nodes, it opens with its proxies collapsed. Select a proxy, then click **Show** and the number of items, or **Hide** and the number of items, to open or close what it reached. Use **Collapse all** and **Expand all** to do the same for every proxy.
* Select **Enter full screen** on the graph to read it at full size, and **Exit full screen** to return.

### Show or hide unused access

When the lineage holds nodes with access and no calls, the **Show unused access** switch appears. It's off when the page opens, so the graph, the search, and the folds work without those nodes. Turn it on to draw the nodes with the **Not called** badge, together with their edges. A link to one of these nodes opens the page with the switch on.

### Read what governs an access

On an agent's lineage, select a proxy and open **Governed by** to see what governs the access of the agent to that proxy. The line sums it up, for example `Gold plan · API Key · 2 guardrails`. Open it to read the following:

* The subscriptions of the agent's application to the proxy, with their plan, how the plan has the application prove itself, and their status. An access that comes through an API Product reads **Through an API Product**.
* For an LLM Proxy, the Guardrails it runs on each phase, or **No Guardrail runs on this proxy.**
* For an MCP Proxy, whether it holds tool calls for approval, as **Human approval on** or **Human approval off**.

Each part appears only if you may read it. When a part is left out, the details say **Some settings of this proxy are not shown to you.** On a proxy's lineage, select a consumer to see the subscription it calls with, and select the proxy to see its own Guardrails or approval setting.

## Read who called an agent

An agent's lineage also draws who called the agent, when an A2A Proxy fronts it. Select the A2A Proxy, and **Called by** lists the agents and applications that called the agent through it, most calls first. Calls that carry no application are listed as **No application**. In the **Table** view, a **Callers** table lists the same callers.

When nobody called the agent through its A2A proxy in the range, the page reads **No agent or application called this agent through its A2A proxy in this range.**

## What the graph doesn't show

The graph has the following limits:

* **Only what the gateway recorded.** A range with no calls reads **No gateway traffic in this range**. The agent or proxy stays on the page, and the page counts the proxies that have access and weren't called.
* **Only what you may read.** The lineage draws only proxies whose analytics you may read. When some are left out, the page reads **Some proxies are not shown. You do not have permission to read their analytics.** The same applies to the callers of an agent. On a proxy's lineage, when you can't read the subscriptions of the proxy, the page reads **Access not used and subscription statuses are not shown. You do not have permission to read the subscriptions of this proxy.** When you can't read the subscriptions of an API Product that holds the proxy, the page reads **Subscriptions through an API Product that holds this proxy, and the access they give, are not shown. You do not have permission to read the subscriptions of that API Product.** A proxy you may not read is never described as unused.
* **Only the most-called items.** The page shows the 20 most-called models, tools, prompts, or resources of each proxy. It shows the 20 consumers with the most calls on a proxy. It shows the 20 agents and applications that called an agent the most through each A2A Proxy. A note on the page says when it left some out. The proxy still counts every call.
* **A page that can't read traffic.** When the gateway's traffic can't be read for the range, the page reads **Gateway traffic could not be read**. Click **Retry**.

## Next steps

* [Manage a registered agent](../import/manage-a-registered-agent.md). Read what each page of an agent holds.
* [Inspect your agent log](../observe/inspect-your-agent-log.md). Read a single request span by span.
