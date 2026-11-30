---
description: Set an agent's identity from Gravitee Access Management, an external identity provider, or the Entra Agent ID found when the agent was imported from Azure AI Foundry.
---

# Set an agent's identity

An agent needs an identity so you can tell which agent is calling, what it is allowed to do, and which activity belongs to it. The identity is an OAuth client, because that's how the agent proves who it is.

Set the client from the agent's **Identity** page, under **Agent**. Alternatively, start from **Set up identity** on the agent's **Overview**. See [Manage a registered agent](manage-a-registered-agent.md).

Choose one of three ways to set it. Setting the identity also creates the gateway application for the agent. Proxy subscriptions belong to that application, which links all the agent's activity on the gateway.

## Use Gravitee Access Management

Recommended: Gravitee creates and manages the OAuth client in Access Management. Connect Access Management first if it isn't connected yet.

Choose one of the following options:

* **Create in Access Management** opens the Access Management wizard on this agent. The wizard creates the OAuth client, named after the agent, and the gateway application with it. When you finish, you return to **Identity**.
* **Use an existing client** links a client that already exists in Access Management. Choose only a client that isn't already another agent's identity. The client is left unchanged, and it stays in Access Management if you later delete the identity.

## Register an Agent Identity Provider

Register an external provider before an agent uses a client from it. You register the provider once and reuse it for every agent whose identity it manages.

1. Open **Agent Identity Providers** in the Catalog.
2. Add the provider.
3. Enter a name for the provider.
4. Enter the issuer URL of its OAuth server. This URL is the `iss` value in the tokens the provider issues.

If an Access Management instance is linked at the platform level, Access Management is set as an Agent Identity Provider automatically. You don't register it yourself.

## Use an external identity provider

Use this option when the OAuth client already exists at another provider, such as Microsoft Entra or Okta.

1. Open the agent's **Identity** page.
2. Choose **Associate OAuth client**.
3. Select the **Identity Provider**.
4. Enter the **OAuth client ID**.
5. Associate the client.

Configure the OAuth application in your identity provider so the agent can obtain tokens.

## Use the Entra Agent ID from an Azure AI Foundry import

When an agent is imported from Azure AI Foundry and the import found its Microsoft Entra identity, use that Entra Agent ID as the agent's identity. The agent keeps the client it already runs with, and nothing changes in Entra.

## Verification

1. Open the agent's **Identity** page.
2. Confirm the page shows the OAuth client you set.

## Next steps

* [Manage a registered agent](manage-a-registered-agent.md). Return to the agent's **Overview**.
* [Read the models an agent uses](subscribe-an-agent-to-an-llm-proxy.md). The agent reaches models through a subscription on its gateway application.
