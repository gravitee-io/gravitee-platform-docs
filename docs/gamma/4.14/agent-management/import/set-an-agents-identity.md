---
description: Set an agent's identity from Gravitee Access Management, an external identity provider, or the Entra Agent ID found when the agent was imported from Azure AI Foundry.
---

# Set an agent's identity

An agent's identity is the OAuth client it uses to prove who it is. Delegated access, authorization policies, and observability all rely on that client. You can set it in three ways.

| Way | When to use it |
| --- | --- |
| **Gravitee Access Management** | Gravitee creates the OAuth client, or you link one that already exists in Access Management. |
| **An external identity provider** | The OAuth client already exists somewhere else, such as Microsoft Entra or Okta. |
| **An Azure AI Foundry import** | The agent came from Azure AI Foundry, and the import already knows its Entra Agent ID. |

Setting the identity also creates the gateway application that acts for the agent. Proxy subscriptions belong to that application.

## Open the Identity page

1. In the Gamma console, open **Agent Management**.
2. In the **Catalog** section of the sidebar, select **Agents**.
3. Click the agent's name.
4. Under **Agent** in the agent's sidebar, click **Identity**.

You can also open it from the agent's **Overview**. Under **Set up this agent**, choose **Set up identity** on **Give the agent an identity**. See [Manage a registered agent](manage-a-registered-agent.md).

Until an identity is set, the page offers **Gravitee Agent Identity (Access Management)** and **External Identity Provider**. If the agent was imported from Azure AI Foundry and the import found an Entra identity, that option appears above the two cards.

## Use Gravitee Access Management

**Gravitee Agent Identity (Access Management)** is marked **Recommended**. Gravitee creates and manages the agent's OAuth client in Access Management.

* **Create in Access Management** opens the Access Management wizard on this agent. The page is titled **Create an identity for** the agent. You use the wizard to create the OAuth client, named after the agent, and the gateway application with it. **Back to Identity** returns you to this page.
* **Use an existing client** links a client that already exists in Access Management. Only clients that are not already another agent's identity are listed. The client itself is left unchanged, and it stays in Access Management if you later delete the identity.

If Access Management is not connected, choose **Connect Access Management** before you create the identity.

## Use an external identity provider

Use this when the OAuth client already exists at another provider, such as Microsoft Entra or Okta.

1. Click **Associate OAuth client**.
2. Choose the **Identity Provider**.
3. Enter the **OAuth client ID**.
4. Click **Associate**.

Make sure the OAuth application in your IAM is configured so the agent can obtain tokens.

## Use the Entra Agent ID from an Azure AI Foundry import

If the agent was imported from Azure AI Foundry and the import found its Microsoft Entra identity, the page offers that Entra Agent ID first, under **The import found a Microsoft Entra identity for this agent**. Using it does not change anything in Entra. The agent keeps the client it already runs with.

The alert shows:

| Field | What it shows |
| --- | --- |
| **OAuth client ID** | The Entra Agent ID. |
| **Agent blueprint ID** | The blueprint ID, when the import has one. |
| **Issuer URL** | The issuer of the Entra identity. |
| **Agent Identity Provider** | The provider registered for that issuer, or **None registered for this issuer yet**. |

**Use this identity** associates the client. If no provider is registered for the issuer, **Add the provider and use this identity** adds one named **Microsoft Entra** and then associates the client. If you cannot add a provider, an administrator does that under **Agent Identity Providers**.

You can skip this and set the identity with Access Management or another provider instead.

## After the identity is set

The **Agent Identity** card shows the **OAuth client ID**, the identity type (**OAuth Client**), the **Agent Identity Provider**, and the **Gateway application**. **Open Application** opens the application in Platform Management. **Open in Access Management** is available when the client lives there.

**Other Credentials**, below the identity, lists the API keys and other credentials from the agent's proxy subscriptions. You only read them on this page.

## Next steps

* [Manage a registered agent](manage-a-registered-agent.md). Return to the agent's **Overview**.
* [Read the models an agent uses](subscribe-an-agent-to-an-llm-proxy.md). The agent reaches models through a subscription on its gateway application.
