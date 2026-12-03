---
description: >-
  Stop an agent from its page in the Catalog, which pauses its gateway
  subscriptions, stops the A2A Proxy in front of it, and disables it at its
  provider, or stop a proxy on its own.
---

# Agent kill switch

The kill switch takes an agent out of service in one move. The **Stop agent** button on the agent's page pulls up to three levers. It pauses the subscriptions the agent holds at the gateway, stops the A2A Proxy that fronts the agent, and, for an agent imported from an agent provider, disables the agent at that provider. **Start agent** releases what the stop pulled. A stop is reversible, and the dialog lists each step before you confirm.

A proxy has a stop of its own on its **Settings** page, which cuts the traffic that proxy carries whoever the consumer is. This page covers both switches.

## What the agent switch reaches

The **Stop agent** dialog lists the levers that apply to your agent, in the order a stop pulls them. The agent switch has the following three levers:

* **Gateway subscriptions**. Every accepted subscription of the application acting for the agent is paused. The agent's own calls to the LLM, MCP, and A2A Proxies it subscribes to are then rejected at the gateway, while its callers can still reach it. The dialog reads, for example, **Pause its access to 2 tools and 1 model.**
* **A2A proxy**. The API of the A2A Proxy that fronts the agent is stopped on the gateway. Callers that reach the agent through Gravitee are refused at the gateway. Callers that reach the agent directly are not cut.
* **Agent provider**. For an agent imported from an agent provider, Gravitee asks the provider to disable the agent, and to enable it again on start. Callers are refused whether they come through Gravitee or not.

If no A2A Proxy fronts the agent, the dialog shows no row for that lever. Any other lever that doesn't apply appears as **Skipped**, with the reason. The following examples show the reasons:

* **Its application holds no accepted subscription to a proxy.**
* **No application acts for this agent at the gateway.** The agent gets an application with its identity. Create it on the agent's **Identity** page. Until then, the **Models**, **Tools**, and **Agents** pages offer **Create application on Identity**.
* **Not imported from an agent provider.** The provider lever applies only to an agent imported from a provider that can both disable and enable the agent again. A provider that can't enable the agent again is skipped, because a stop couldn't be undone from Gravitee.
* **The A2A Proxy was stopped outside the kill switch.** The switch leaves it alone and doesn't start it on **Start agent**. Start it from the proxy.
* **The agent is already disabled at its provider outside Gravitee.** Start it there.

The **Stop agent** button appears only when at least one lever can reach the agent. That is the case when an A2A Proxy fronts it, its application subscribes to a proxy, or it was imported from a provider that can stop and start it. Otherwise the agent's **State** reads **N/A**.

{% hint style="warning" %}
A stop pauses only the subscriptions of the agent's own application. A tool whose plan doesn't require a subscription stays reachable. The dialog names such a tool and links to its plan, where you can require a subscription.
{% endhint %}

## Permissions

The following rules apply to stopping and starting an agent:

* To stop or start an agent, you need the update permission on the AI Catalog.
* Each lever takes the permission of the same action done by hand. Pausing or resuming a subscription takes the subscription update permission on its proxy. Stopping or starting the A2A Proxy takes the update permission on its API definition.
* A stop is all or nothing. If you lack the permission for one lever, no lever runs, and the lever you can't pull reads **Not permitted**. A start is the same: **Start agent** is disabled, with a tooltip, when you can't start the A2A Proxy or resume a subscription the stop paused.

## Stop an agent

1. In the Gamma console, open **Agent Management**.
2. In the **Catalog** section of the sidebar, select **Agents**.
3. Click the agent's name.
4. On the **Overview** section, click **Stop agent**.
5. In the **Stop *agent name*?** dialog, read the steps. Each shows **Planned**, **Skipped**, or **Not permitted**.

    <figure><img src="../.gitbook/assets/gamma-aim-stop-agent-dialog.png" alt="The stop dialog over the agent's page, with the Gateway subscriptions row marked Skipped, the A2A proxy row marked Planned, the Agent provider row marked Skipped, and the Cancel and Stop agent buttons"><figcaption><p>The stop dialog lists each lever and whether it is planned or skipped</p></figcaption></figure>
6. Click **Stop agent**. The button reads **Stopping…** while the stop runs.

**Stop agent** stays disabled until the console has read the state of each lever, which takes up to three seconds. The dialog reads **Checking the A2A proxy…**, or **Checking** followed by the name of the provider source, while it reads. When nothing applies, the dialog reads **Nothing to stop.** If the levers can't be read, it shows **Agent switch not read**.

The following three outcomes are possible:

* **Stopped**. Every lever answered. The notification reads *agent name* **stopped**.
* **Not fully stopped**. At least one lever failed or has not applied the stop yet. A dialog titled *agent name* **not fully stopped** reads **N of M tasks done.** and gives one row per lever, marked **Done**, **Not applied yet**, or **Failed**. The levers that answered stay pulled, and the agent is recorded as stopped. Click **Try again** to run the stop again, or **Close**.
* **Not stopped**. Every lever failed, so nothing changed. The dialog reads **Nothing changed.** If the request itself fails, the **Stop *agent name*?** dialog shows the error.

A stop pulls the levers in this order, so calls through Gravitee are cut before the provider, which takes seconds to answer:

1. **Gateway subscriptions**.
2. **A2A proxy**.
3. **Agent provider**.

A lever that fails doesn't keep the others from running.

After a stop, the **State** field on the agent's **Overview** reads **Stopped**, and so does the **State** column of the **Agents** list.

<figure><img src="../.gitbook/assets/gamma-aim-stopped-agent.png" alt="The Overview of a stopped agent: the action bar offers Start agent, Edit, Publish, Retire agent, and Remove, and the State field reads Stopped"><figcaption><p>A stopped agent: the State reads Stopped and the bar offers Start agent</p></figcaption></figure> While a stop or start runs, the list reads **Stopping** or **Starting**.

The **State** of a stopped agent is read live from each lever. It reads **Partly stopped** when something the stop pulled was undone outside Gravitee, for example when the provider enabled the agent again or someone started the A2A Proxy. **Start agent** and **Stop agent** are both offered. The **Stop *agent name*?** dialog lists the undone lever as **Planned**, and **Stop agent** pulls it again.

For an agent imported from a provider, the **Provider state** field on the **Overview** shows the state the provider reported. It can disagree with **State** for a while, because a provider applies a change after it acknowledges it.

## Start an agent

1. On the agent's **Overview** section, click **Start agent**.
2. If the **Start *agent name*?** dialog opens, read it, then click **Start agent**.

The **Start *agent name*?** dialog opens only when a start leaves subscriptions paused. It reads **N subscriptions paused before the stop stay paused.** and lists them. Otherwise the start runs at once.

A start releases the levers in the reverse of the stop order:

1. **Agent provider**.
2. **A2A proxy**.
3. **Gateway subscriptions**.

The start resumes only the subscriptions the stop paused, those paused at or after the stop began. A subscription somebody paused before the stop stays paused. A subscription somebody paused by hand while the agent was stopped counts as the stop's and is resumed. A notification reading *agent name* **started** confirms the move. A dialog titled *agent name* **not fully started** or *agent name* **not started** reports a lever that failed, and **Try again** runs the start again. The **State** returns to **Running** once every lever is released.

## What the agent switch leaves in place

The agent switch leaves the following in place:

* **The gateway application and its subscriptions**. The subscriptions are paused, not closed or recreated, and their keys stay as they are, so nothing has to be approved again.
* **The agent's entry in the Catalog**. A stop doesn't change the agent's catalog state, and it isn't a removal. **Remove** in the same bar of actions is the action that deletes the agent.
* **The LLM and MCP Proxies**. The proxies its subscriptions were made on keep running for every other consumer. The A2A Proxy that fronts the agent is the exception: it's stopped with the agent and started with it.

## Review an agent stop or start

Every agent stop and start is recorded in the audit log as an `AGENT_STOPPED` or `AGENT_STARTED` event. The entry holds the agent, the outcome, and what each lever did, failures included, so the record shows what was really cut.

## Stop a proxy

A proxy stop cuts off the traffic the proxy carries. The gateway stops accepting requests for that proxy, and the subscriptions consumers hold are preserved, so a stop is reversible. The control works the same way for an LLM Proxy, an MCP Proxy, and an A2A Proxy.

1. In the module sidebar, click the list of proxies: **LLM Proxies**, **MCP Proxies**, or **A2A Proxies**.
2. Click the proxy you want to control.
3. In the **General** group of the proxy's sidebar, click **Settings**.
4. Scroll to the **Runtime** card. The card reads **These actions alter the runtime state of your LLM proxy on the gateway.**, with the type of proxy you opened.
5. Click the stop action. The button names the type of proxy, so it reads **Stop LLM proxy**, **Stop MCP proxy**, or **Stop A2A proxy**.

The button reads **Stopping…** while the request is in flight. The card states the effect of the action: **Gateway stops accepting requests. Subscriptions are preserved.** When the request completes, the **Status** row of the **Details** panel reads **Stopped**.

{% hint style="warning" %}
The stop action has no confirmation dialog. The proxy stops as soon as you click, and the change reaches the gateway without a separate deployment.
{% endhint %}

The **Details** panel is read-only. It lists **Owner**, **Created**, **Updated**, **Visibility**, **Lifecycle**, and **Status**, and the **Status** row reads either **Started** or **Stopped**.

## Restart a proxy

A stopped proxy is restarted from the same card. To restart it, follow these steps:

1. On the proxy's **Settings** page, scroll to the **Runtime** card.
2. Click the start action. The button reads **Start LLM proxy**, **Start MCP proxy**, or **Start A2A proxy**.

The button reads **Starting…** while the request is in flight. The card describes the effect as **Gateway starts accepting requests for this proxy.** When the request completes, the **Status** row reads **Started**.

## What a proxy stop leaves in place

A proxy stop leaves the following in place:

* **Subscriptions**. Consumers keep the subscriptions they hold.
* **Plans and policies**. The configuration of the proxy is untouched.
* **The proxy itself**. A stop isn't a delete.

While a proxy is started, the delete action in the **Runtime** card is unavailable. The card reads **A running or published LLM proxy cannot be deleted.**, with the type of proxy you opened. Stop the proxy first if you intend to delete it.

## Review a proxy stop or start

Every proxy stop and start is recorded in the audit log of the proxy, under the event `API_UPDATED`. To review it, follow these steps:

1. In the **Monitoring** group of the proxy's sidebar, click **Audit Logs**.
2. Open the **Event** filter and select `API_UPDATED`.

The table lists **Date**, **Actor**, **Event**, and **Target** for each entry.

## Verification

1. Stop an agent, and confirm that its **State** on the **Overview** section reads **Stopped**.
2. Start the agent, and confirm that its **State** reads **Running**.

## Next steps

* [Manage a registered agent](../import/manage-a-registered-agent.md). Find the actions bar and the rest of the agent's page.
* [Manage subscriptions](../publish/manage-subscriptions.md). Act on one consumer's subscription instead of stopping the whole proxy.
* [Connect integrations](../import/connect-integrations.md). Connect the agent provider the provider lever depends on.
