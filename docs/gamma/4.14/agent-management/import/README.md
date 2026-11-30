---
hidden: false
noIndex: false
description: The Catalog group of the Agent Management sidebar holds the models, servers, tools, prompts, resources, skills, agents, and identities your agents use.
---

# Catalog

The **Catalog** group of the Agent Management sidebar holds the **AI Models**, **MCP Servers**, **Prompts**, **MCP Resources**, **Tools**, **Knowledge & Data**, **Skills**, **Agents**, and **Agent Identity** pages.

* [**Integrations**](integrations/README.md). Integrations bring models and agents from outside Gamma into the Catalog.
* [**Add an AI model**](add-an-ai-model.md). Add an AI model to the Catalog so authorization policies, observability, and cost attribution can reference it.
* [**Add an MCP Registry**](add-an-mcp-registry.md). Importing MCP servers in bulk from an external registry is planned for a future release.
* [**Register an MCP server**](register-an-mcp-server.md). Register an MCP server to add it to the Catalog with its tools, resources, and prompts.
* [**Import an MCP server manually**](import-an-mcp-server-manually.md). Import an MCP server manually to add a server that the control plane can't reach to the Catalog, from the list responses you collect.
* [**Import prompts**](import-prompts.md). Prompts are reusable, parameterized templates discovered from registered MCP servers and cataloged for governance.
* [**Add MCP resources**](add-mcp-resources.md). MCP resources are read-only data items agents use as context, discovered from registered MCP servers.
* [**Create API tools**](create-api-tools.md). Expose REST APIs governed in API Management as agent-accessible tools in the Catalog.
* [**Create workflow tools**](create-workflow-tools.md). Chain operations from your APIs in API Management into one MCP tool that the gateway runs.
* [**Add a knowledge source**](add-knowledge-source.md). Add a knowledge source so agents can read documentation and reference material as context.
* [**Upload skills**](upload-skills.md). Upload a skill package so agents can consume it as an MCP resource and you can govern it.
* [**Manage a registered agent**](manage-a-registered-agent.md). A registered agent's page in the Catalog is the hub for everything Gamma holds and controls for it.
* [**Set an agent's identity**](set-an-agents-identity.md). Set the OAuth client from Gravitee Access Management, an external identity provider, or the Entra Agent ID found on an Azure AI Foundry import.
* [**Give an agent an identity**](give-an-agent-an-identity.md). The Identity page of an agent creates the gateway application that acts for it and gives that application an OAuth identity from Gravitee Access Management.
* [**Read an agent's endpoints**](route-an-agent-through-an-a2a-proxy.md). The Endpoints page of an agent lists how to reach it, and the A2A Proxy that fronts it.
* [**Read the models an agent uses**](subscribe-an-agent-to-an-llm-proxy.md). Models, Tools, and Agents list what a provider reported and what a subscription grants. You subscribe on the proxy, in the Developer Portal, through automation, or a similar path.
* [**Read the tools an agent calls**](subscribe-an-agent-to-an-mcp-proxy.md). The Tools page lists tools the provider reported and tools an MCP Proxy subscription grants.
* [**Read the agents an agent calls**](read-the-agents-an-agent-calls.md). The Agents page lists other agents an A2A Proxy subscription grants. A source does not yet report which agents an agent calls.
* [**Agent kill switch**](../build/agent-killswitch.md). Stop an agent in one move from its page in the Catalog, which stops the A2A Proxy in front of it, pauses its gateway subscriptions, and disables it on Azure AI Foundry, or stop a proxy on its own.
* [**Create an agent identity**](../build/create-an-agent-identity.md). Register an agent as an OAuth client in Gravitee Access Management with a persona that fits how it runs.

<figure><img src="../.gitbook/assets/gamma-aim-dashboard.png" alt="Agent Management Import catalog showing eight entity type cards"><figcaption><p>The Import section of the Agent Management dashboard. Each card links to a Catalog entity type. The full set of import operations — including integrations, API tools, and Event tools — is listed below.</p></figcaption></figure>
