---
description: Set an agent's identity from Gravitee Access Management, an external identity provider, or the Entra Agent ID found when the agent was imported from Azure AI Foundry.
---

# Set an agent's identity

An agent's identity is the OAuth client it uses to prove who it is. Delegated access, authorization policies, and observability rely on that client.

Set the client from the agent's **Identity** page, under **Agent**. You can also start from **Set up identity** on the agent's **Overview**. See [Manage a registered agent](manage-a-registered-agent.md).

You can set it in three ways. Setting it also creates the gateway application for the Agent. Proxy subscriptions belong to that application so you can link all agent activity on the gateway.

## Use Gravitee Access Management

This is the recommended way. Gravitee creates and manages the OAuth client in Access Management.

* **Create in Access Management** opens the Access Management wizard on this agent. The wizard creates the OAuth client, named after the agent, and the gateway application with it. When you finish, you return to **Identity**.
* **Use an existing client** links a client that already exists in Access Management. Only clients that are not already another agent's identity can be chosen. The client is left unchanged, and it stays in Access Management if you later delete the identity.

Connect Access Management first if it is not connected yet.

## Use an external identity provider

Use this when the OAuth client already exists at another provider, such as Microsoft Entra or Okta. Choose **Associate OAuth client**, pick the **Identity Provider**, enter the **OAuth client ID**, and associate it.

Make sure the OAuth application in your IAM is configured so the agent can obtain tokens.

## Use the Entra Agent ID from an Azure AI Foundry import

When an agent is imported from Azure AI Foundry and the import found its Microsoft Entra identity, use that Entra Agent ID as the agent's identity. The agent keeps the client it already runs with, and nothing changes in Entra.

If no identity provider is registered for that issuer, add one and then use the identity. The provider is offered as **Microsoft Entra**. An administrator adds it under **Agent Identity Providers** when you cannot.

You can skip the imported identity and use Access Management or another provider instead.

## Once the identity is set

Open the gateway application in Platform Management, or open the client in Access Management when it lives there. API keys and other credentials from the agent's proxy subscriptions are listed with the identity.

## Next steps

* [Manage a registered agent](manage-a-registered-agent.md). Return to the agent's **Overview**.
* [Read the models an agent uses](subscribe-an-agent-to-an-llm-proxy.md). The agent reaches models through a subscription on its gateway application.
