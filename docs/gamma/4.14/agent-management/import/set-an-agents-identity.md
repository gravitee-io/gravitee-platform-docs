---
description: Set an agent's identity from Gravitee Access Management, an external identity provider, or the Entra Agent ID found when the agent was imported from Azure AI Foundry.
---

# Set an agent's identity

An agent's identity is the OAuth client it presents to prove who it is. The **Identity** page uses that client for delegated access, authorization policies, and observability. You set it in one of three ways.

| Way | When to use it |
| --- | --- |
| **Gravitee Access Management** | Gravitee creates the OAuth client, or you link a client that already exists in Access Management. |
| **An external identity provider** | The OAuth client already exists at another provider, such as Microsoft Entra or Okta. |
| **An Azure AI Foundry import** | The agent was imported from Azure AI Foundry, and the import found its Entra Agent ID. |

The gateway application that acts for the agent is created with the identity. Subscriptions to proxies belong to that application.

## Open the Identity page

1. In the Gamma console, open **Agent Management**.
2. In the **Catalog** section of the sidebar, select **Agents**.
3. Click the agent's name.
4. In the **Agent** group of the agent's sidebar, click **Identity**.

On the agent's **Overview**, **Set up this agent** lists **Give the agent an identity**. **Set up identity** opens this page. See [Manage a registered agent](manage-a-registered-agent.md).

The page heading is **Identity**. It reads **Manage this Agent's Identity that is used for the Agent to prove who it is, delegated access, authorization policies, and observability. An Agent may also have other credentials tied to it, such as API Keys, although it is not recommended.**

An agent with no identity yet shows two cards, **Gravitee Agent Identity (Access Management)** and **External Identity Provider**. When the agent was imported from Azure AI Foundry and the import found an Entra identity, that offer sits above the two cards.

## Use Gravitee Access Management

The **Gravitee Agent Identity (Access Management)** card carries a **Recommended** badge. It reads **Gravitee creates and manages this agent's OAuth client in Access Management.**

* **Create in Access Management** creates a new OAuth client for the agent. The client takes the agent's name, and the gateway application is created with it.
* **Use an existing client** links a client that already exists in Access Management. The panel reads **Only clients that are not the identity of an agent yet are listed.** The client is not changed, and it stays in Access Management if the identity is deleted later.

When Access Management is not connected, the card reads **Access Management is not connected yet. Once it is, an identity can be created for this agent here.** and offers **Connect Access Management**.

## Use an external identity provider

The **External Identity Provider** card reads **Use an OAuth client that already exists in another provider, such as Microsoft Entra or Okta.**

1. Click **Associate OAuth client**.
2. Under **Identity Provider**, choose the provider. The sheet reads **Choose the Identity Provider and enter the OAuth client ID that already exists there.**
3. Under **OAuth client ID**, enter the client ID.
4. Click **Associate**.

Gamma does not create the client at that provider. The client must already exist there. When no provider is registered, the card offers **Add Identity Provider**, or it tells you that an administrator adds one in **Agent Identity Providers**.

## Use the Entra Agent ID from an Azure AI Foundry import

When an agent is imported from Azure AI Foundry and the import found its Microsoft Entra identity, the **Identity** page offers that Entra Agent ID before the other two ways. The alert reads **The import found a Microsoft Entra identity for this agent.** It says **Use it as the agent's identity, or choose another option below. The agent keeps the client it already runs with; nothing changes in Entra.**

The alert lists what the import found:

| Field | What it shows |
| --- | --- |
| **OAuth client ID** | The Entra Agent ID. |
| **Agent blueprint ID** | The blueprint ID, when the import has one. |
| **Issuer URL** | The issuer of the Entra identity. |
| **Agent Identity Provider** | The provider registered for that issuer, or **None registered for this issuer yet**. |

**Use this identity** associates that client. **Add the provider and use this identity** adds the provider first, offered as **Microsoft Entra**, and then opens the same association. A user who cannot add a provider is told that an administrator adds one in **Agent Identity Providers**.

You can still ignore the import and set the identity with Access Management or another provider instead.

## Read the identity

Once the agent has an identity, the **Agent Identity** card shows the **OAuth client ID**, the **Identity type** **OAuth Client**, the **Agent Identity Provider**, and the **Gateway application**. **Open Application** opens the application in Platform Management. **Open in Access Management** appears when the client lives there.

**Other Credentials**, below the identity, lists the API keys and other credentials the agent's subscriptions hold. Nothing in that table is changed from this page.

## Next steps

* [Manage a registered agent](manage-a-registered-agent.md). Return to the agent's **Overview**.
* [Read the models an agent uses](subscribe-an-agent-to-an-llm-proxy.md). A subscription on the gateway application is what lets the agent call a model.
