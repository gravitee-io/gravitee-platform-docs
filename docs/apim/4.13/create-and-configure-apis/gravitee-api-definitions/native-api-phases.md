---
description: Connectors declare which phases they support on a native API Management 4.13 API. Compare the supported connector modes.
---

# Native API phases

## Supported connector modes

Connectors declare which phases they support. The Entrypoint Connect mode is available only on entrypoint connectors.

| Connector | Supported Modes |
|:----------|:----------------|
| Native Kafka Entrypoint | `ENTRYPOINT_CONNECT`, `INTERACT`, `PUBLISH`, `SUBSCRIBE` |
| Native Kafka Endpoint | `INTERACT`, `PUBLISH`, `SUBSCRIBE` |
| Agent-to-Agent Entrypoint | `ENTRYPOINT_CONNECT`, `SUBSCRIBE`, `PUBLISH` |
| Agent-to-Agent Endpoint | `SUBSCRIBE`, `PUBLISH` |

{% hint style="danger" %}
**No longer supported.** The Agent to Agent entrypoint and endpoint don't work in APIM 4.11 and later. An API that uses them returns `503 Service Unavailable` for every request. Gravitee no longer supports these plugins and removes them from the APIM distribution in 4.15. To expose an agent through the Gateway, use an [A2A Proxy](../../ai-agent-management/create-an-a2a-proxy.md) instead.
{% endhint %}
