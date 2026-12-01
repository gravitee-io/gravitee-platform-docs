# Authorization List Filter Policy

### Choose a list preset

Each preset tells the policy where the list is in the response and which field identifies each entry.

| List | List in the response | Entry identifier |
| --- | --- | --- |
| `MCP_TOOLS` | `result.tools` | `name` |
| `MCP_PROMPTS` | `result.prompts` | `name` |
| `MCP_RESOURCES` | `result.resources` | `uri` |
| `LLM_MODELS` | `data` | `id`, without its `provider:` prefix |
| `CUSTOM` | Set in **List path** | Set in **Entry id path** |

For `LLM_MODELS`, the policy strips everything up to and including the first `:` before it asks the PDP. For example, `openai:gpt-4o:mini` is sent as `gpt-4o:mini`. The filtered response keeps the full original `id`.

### Unchanged responses, empty lists, and cache headers

The policy leaves these responses unchanged:

- Responses with a non-2xx status.
- Responses with status `204`.
- For MCP presets, an upstream JSON-RPC error, which reaches the client as sent.

An empty list is returned without asking the PDP. An entry with no id where the preset or the **Entry id path** expects one is removed.

When the policy rewrites a body or returns a failure response, it changes the cache headers the caller receives:

- It sets `Cache-Control` to `private, no-store`.
- It removes `ETag`, `Last-Modified`, `Surrogate-Control`, `CDN-Cache-Control`, and `Cloudflare-CDN-Cache-Control`.

