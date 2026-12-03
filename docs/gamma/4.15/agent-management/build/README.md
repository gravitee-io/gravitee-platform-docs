---
hidden: false
noIndex: false
description: The Secure group of the Agent Management sidebar holds Guardrails and the proxies that govern LLM, MCP, and agent-to-agent traffic.
---

# Secure

The **Secure** group of the Agent Management sidebar holds **Guardrails** and the **LLM Proxies**, **MCP Proxies**, and **A2A Proxies** pages.

* [**Guardrails**](guardrails.md). Create a reusable guardrail policy sequence and turn it on for an LLM Proxy.
* [**LLM Proxies**](llm-proxies/README.md). Create, design, and publish an LLM Proxy that routes model traffic through the AI Gateway.
* [**MCP Proxies**](mcp-proxies/README.md). Create and govern an MCP Proxy that fronts an upstream MCP server with authentication, policies, and observability.
* [**A2A Proxies**](a2a-proxies/README.md). Expose an upstream agent behind the AI Gateway with an A2A Proxy, then configure and secure it.
* [**Manage subscriptions**](../publish/manage-subscriptions.md). Consumers subscribe to the published plans of a Gamma LLM, MCP, or A2A Proxy.
* [**Broadcast messages to proxy consumers**](broadcast-messages-to-proxy-consumers.md). Send a one-way announcement to the consumers of a Gamma LLM, MCP, or A2A Proxy.
* [**Configure properties for your proxies**](configure-properties-for-your-proxies.md). Properties are key and value pairs Gamma policies read at runtime through the Expression Language.
* [**Promote your proxies to another environment**](promote-your-proxies-to-another-environment.md). Send a copy of an LLM, MCP, or A2A Proxy to another environment through Gravitee Cloud, and accept or reject the request there.
* [**Manage user permissions for your proxies**](manage-user-permissions-for-your-proxies.md). Add members to an LLM, MCP, or A2A Proxy, manage its groups, and transfer its ownership.
* [**Manage metadata for your proxies**](manage-metadata-for-your-proxies.md). Manage the metadata of an LLM, MCP, or A2A Proxy from its Metadata page.
* [**Configure resources for your proxies**](configure-resources-for-your-proxies.md). Create and manage the resources that the policies of an LLM, MCP, or A2A Proxy reference at runtime.
* [**Monitor proxy and agent activity**](../observe/monitor-proxy-activity.md). Read the 24-hour activity snapshot on the Overview page of an LLM Proxy or MCP Proxy, and the Activity page of an agent.
