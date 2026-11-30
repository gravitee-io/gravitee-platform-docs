---
description: Create a Guardrail in Gamma and turn it on for an LLM Proxy. A Guardrail is a reusable policy sequence, and it is not a Guardian Agent.
---

# Guardrails

A **Guardrail** is a reusable sequence of guardrail policies that monitors, blocks, and redacts AI traffic on the proxies that turn it on. You define it once for the environment, deploy it, and then turn it on from an LLM Proxy. Every proxy that turns it on runs the same deployed sequence.

This is the feature previously called Guardians. A Guardrail is not a Guardian Agent. A Guardian Agent is an agent with a guardian entrypoint. It is listed in the Catalog and bound to an LLM Proxy from that proxy's **Guardian** page. A Guardrail is a policy sequence under **Secure**, and an LLM Proxy turns it on from its **Guardrails** page. This page does not cover Guardian Agents.

In 4.14 a Guardrail can be written for an **LLM proxy** only. **MCP proxy** and **A2A proxy** are shown on the create page as **not supported yet**.

## Open the Guardrails page

1. In the Gamma console, open **Agent Management**.
2. Under **Secure**, select **Guardrails**.

The page heading is **Guardrails**. When the environment has none, the page reads **Reusable guardrail policies in front of your AI traffic** and offers **Create Guardrail** when you can create one. When the environment has at least one, the description reads **Reusable guardrail policy sequences that monitor, block and redact AI traffic on the proxies that turn them on.**

## Read the list

The search box reads **Search Guardrails…**. When nothing matches, the page reads **No Guardrails match your search.** When the list cannot be loaded, it reads **Could not load Guardrails**.

| Column | What it shows |
| --- | --- |
| **Name** | The Guardrail's name, with its description underneath when it has one. The name opens the Guardrail. |
| **Status** | **Deployed**, **Out of sync**, or **Undeployed**. |
| **API type** | **LLM proxy** in 4.14. |
| **Phase** | **Request** or **Response**. |
| **Guardrail policies** | How many guardrail policies the sequence holds. |
| **Used by** | A dash. The list does not name the proxies. Open the Guardrail and select **Used by** to see them. |
| **Updated** | When the Guardrail last changed. |

The actions menu offers **Delete**.

## Create a Guardrail

Click **Create Guardrail**. The page heading is **Create Guardrail**, and it reads **Choose the traffic it guards and the phase it runs in. You add guardrail policies to it next.** Creating a Guardrail does not deploy it, and it starts with an empty sequence.

**API type** chooses which proxies can turn the Guardrail on. It cannot be changed afterwards.

| API type | What it guards |
| --- | --- |
| **LLM proxy** | Prompts sent to models and the answers they return, through LLM proxies. |
| **MCP proxy — not supported yet** | Tool calls and their results, through MCP proxies. |
| **A2A proxy — not supported yet** | Messages exchanged between agents, through A2A proxies. |

**Phase** is the direction the sequence guards. A Guardrail runs in one phase. Create a second one to guard the other direction.

| Phase | What the page says |
| --- | --- |
| **Request** | **Runs before the API's request policies.** |
| **Response** | **Runs after the API's response policies, before the response is sent to the client.** |

Under **General**, enter a **Name** and an optional **Description**. The name placeholder is **Credential leakage**. A blank name reads **Name is required.** A name the environment already uses reads **A Guardrail of this environment already carries this name.** Click **Create Guardrail**.

The console opens the new Guardrail. Its sidebar has three groups:

| Group | Entry | What the page does |
| --- | --- | --- |
| **Configuration** | **General** | Edits the name and the description. The API type and the phase stay as they were set. |
| **Design** | **Guardrail policy sequence** | The ordered guardrail policies the gateway runs. |
| **Design** | **Resources** | The models and connections the policies use. They are deployed with the Guardrail. |
| **Operations** | **Decisions** | Opens **Decisions** filtered to this Guardrail. |
| **Operations** | **Used by** | The LLM proxies that run this Guardrail. |
| **Operations** | **Deployments** | The deployment history of this Guardrail. |

## Add guardrail policies

On **Guardrail policy sequence**, the description reads **Guardrail policies run one at a time, top to bottom. The order is what the gateway runs on the next deployment.**

Until you add one, the page reads **No guardrail policies yet**. A guardrail policy checks the request or the response and decides whether the call continues, is blocked, or continues with sensitive data redacted. With none, the Guardrail lets everything through.

Click **Add guardrail policy**. The sheet lists the guardrail policies this gateway can run for the Guardrail's API type and phase. The list comes from the policies installed on the gateway. When none applies, it reads **No guardrail policies to add**, and **No guardrail policy installed on this gateway runs on this API type and phase. Installing a guardrail policy plugin that declares both makes it appear here.** Choose one, set its **Name** and its **Configuration**, and click **Add to sequence**. A blank name reads **Name is required.** A name the sequence already uses reads **Another guardrail policy of this sequence already carries this name.** **Add to sequence** does not save the sequence. Click **Save** on the page. **Discard** drops the arrangement.

A request sequence starts at **Request arrives**, **After the API's request policies**, and ends at **Request continues to the backend**. A response sequence starts at **Response arrives**, **After the API's response policies**, and ends at **Response continues to the client**.

## Deploy the Guardrail

A Guardrail does nothing on a proxy until it is deployed. While it is **Undeployed** or **Out of sync**, a banner offers the deploy action. Deploy stays unavailable until at least one guardrail policy is enabled, and the banner then reads **Enable at least one guardrail policy before deploying this Guardrail.** After a successful deploy the status is **Deployed**. Editing the Guardrail after that moves it to **Out of sync** until you deploy again.

## Turn a Guardrail on for an LLM Proxy

1. Open the LLM Proxy.
2. Under **Design**, select **Guardrails**.
3. The page reads **Environment Guardrails this proxy runs on every flow. On a phase with several, they run in this order. Saving applies the sequence to the gateways.**
4. When none is on, it reads **No Guardrail is on**. Click **Turn on Guardrail**.
5. In **Turn on a Guardrail**, choose a deployed LLM Guardrail of this environment. The dialog reads **Deployed LLM Guardrails of this environment. The proxy runs it once you save.** Click **Turn on**.
6. Click **Save**.

**Turn on** only adds the Guardrail to a draft. **Save** applies the sequence. On a proxy that is running, the dialog is **Apply this sequence to the gateways?** and the confirm button is **Save and apply**. Saving applies the sequence to the gateways immediately. It does not send other unpublished changes of the proxy with it.

When there is nothing to add, the dialog reads **No Guardrail to turn on** and **Every deployed LLM Guardrail is already on, or none has been deployed yet.** It offers **Go to Guardrails**.

## See where it runs, and delete it

**Used by** is titled **Used by**. It reads **The APIs that run this Guardrail. While one does, the Guardrail cannot be deleted, undeployed or moved to another phase or to other API types: turn it off on the API first.** In 4.14 those APIs are LLM proxies, and each name opens that proxy's **Guardrails** page. When none runs it, the page reads **No API runs this Guardrail** and **Turn it on from an LLM proxy's Guardrails screen: the proxy will appear here.**

To delete a Guardrail, open the actions menu on the list and click **Delete**. The dialog is **Delete Guardrail?** It says this permanently deletes the Guardrail, its guardrail policy sequence, and its resources. A Guardrail with an active publication cannot be deleted. Undeploy it first from its **Deployments** section. Past decisions stay in the logs. This cannot be undone. Confirm with **Delete Guardrail**.

## Next steps

* [Create an LLM Proxy](create-an-llm-proxy.md). Create the proxy that can turn a Guardrail on.
