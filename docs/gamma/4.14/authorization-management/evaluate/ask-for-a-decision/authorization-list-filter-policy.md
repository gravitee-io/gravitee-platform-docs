---
hidden: false
noIndex: false
description: Hide the tools, prompts, resources, and models that a caller may not use from the lists your gateway returns, with the Gravitee Authorization List Filter (GAPL) policy.
---

# Authorization list filter policy

The **Gravitee Authorization List Filter (GAPL)** policy hides from a list the entries that the caller isn't allowed to use. It works on the following lists in a response: the tools, prompts, and resources that an MCP server lists, the models that an LLM proxy lists on `GET /models`, and any other JSON list.

Without it, every caller sees the full list and finds out that an entry is denied only when the call fails. With it, each caller sees only what the [Authorization PEP policy](authorization-pep-policy.md) lets them call.

You can add it to the flows of HTTP proxy, MCP proxy, and LLM proxy APIs. It runs in the response phase only. The policy and the PDP service that it asks both ship with 4.14.

{% hint style="info" %}
The list is a convenience, not the security check. Keep the Authorization PEP policy on the flow that handles the call: it still decides every call.
{% endhint %}

## What the policy does

An MCP server returns four tools, and alice may call `get_balance` and `list_transactions`, nothing else. The response of the MCP server is:

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"get_balance"},{"name":"list_transactions"},{"name":"transfer_funds"},{"name":"close_account"}]}}
```

Alice receives:

```json
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"get_balance"},{"name":"list_transactions"}]}}
```

For each tool, the policy asks the PDP the question that the Authorization PEP policy asks when the tool is called. For example, the policy asks whether `User::"alice"` may do `tools/call` on `MCPTool::"transfer_funds"`. It asks about the whole list in one request, and keeps the entries that the PDP permits.

## Add the policy

To add the policy, complete the following steps:

1. Add the policy to the **Response** phase of the flow that returns the list:

    | API | Flow |
    |-----|------|
    | MCP proxy | A flow with the MCP method `tools/list`, `prompts/list`, or `resources/list` |
    | LLM proxy | The flow on `GET /models` |
    | HTTP proxy | The flow on the call that returns the list |

2. In **List**, choose the list that the response holds. See [Choose a list](#choose-a-list).
3. Set the subject, the action, the context, and the resource so that the policy asks the PDP the same question as the Authorization PEP policy. See [Ask the same question as the PEP policy](#ask-the-same-question-as-the-pep-policy).

## Choose a list

Each value of **List** tells the policy where the list is in the response and which field identifies each entry:

| List | List in the response | Entry identifier |
| --- | --- | --- |
| `MCP_TOOLS` | `result.tools` | `name` |
| `MCP_PROMPTS` | `result.prompts` | `name` |
| `MCP_RESOURCES` | `result.resources` | `uri` |
| `LLM_MODELS` | `data` | `id`, without its `provider:` prefix |
| `CUSTOM` | Set in **List path**, for example `$.items` | Set in **Entry id path**, for example `accountId` |

For `LLM_MODELS`, the policy strips everything up to and including the first `:` before it asks the PDP. For example, `openai:gpt-4o:mini` is sent as `gpt-4o:mini`. The filtered response keeps the full original `id`.

## Ask the same question as the PEP policy

A list entry is allowed when the PDP permits the call that uses it. Copy the following fields from the Authorization PEP policy on the call, so that both policies build the same request: **Subject type**, **Subject expression**, **Subject properties**, **Action expression**, **Action properties**, **Context**, and **Agent identity**. Set **Resource type** as in the PEP policy, and set **Resource expression** to read the current entry:

| List | Resource expression in this policy | Resource expression in the PEP policy on the call |
| --- | --- | --- |
| MCP tools | `{#context.attributes['mcp_tool_name']}` | `{#context.attributes['mcp_tool_name']}` on `tools/call` |
| MCP prompts | `{#context.attributes['mcp_prompt_name']}` | `{#jsonPath(#request.content, '$.params.name')}` on `prompts/get` |
| MCP resources | `{#context.attributes['mcp_resource_uri']}` | `{#jsonPath(#request.content, '$.params.uri')}` on `resources/read` |
| LLM models | `{#context.attributes['llmproxy.model']}` | `{#context.attributes['llmproxy.model']}` |
| `CUSTOM` | `{#context.attributes['authz.entry']}`, the attribute that holds the ID of the current entry | What your call reads |

The MCP proxy names the tool of a `tools/call` in an attribute, but not the prompt of a `prompts/get` or the resource of a `resources/read`. For those two, the PEP policy reads the name from the request body.

For `CUSTOM`, **Entry attribute** renames the attribute that holds the current entry ID, and **Entity kind** sets the kind that resolves the entry ID. When **Entity kind** is empty, the policy sends the bare ID.

## What the caller gets

The policy keeps an entry when the decision for it is a permit, and removes it otherwise. The following two cases need a closer look:

* **An entry with no ID is removed.** This applies where the list or the **Entry id path** expects an ID and the entry has none.
* **An entry that depends on the call stays.** A list request carries no arguments, so the PDP can't decide a policy that reads them. Take a policy that lets alice call `transfer_funds` only below 100:

  ```text
  permit (principal == User::"alice", action == Action::"tools/call", resource == MCPTool::"transfer_funds")
  when { context.amount < 100 };
  ```

  The tool stays on the list, and the call decides. This works as long as the PEP policy on the call has a **Context (EL-mapped)** row that reads `amount` from the arguments. Then `amount: 50` passes and `amount: 500` is denied. To hide the tool instead, guard the condition with `has`: `when { context has amount && context.amount < 100 }`.

The rule is wider than arguments. An entry stays listed whenever a permit policy fails on a missing attribute that the gateway doesn't set itself. Examples are a context row read from a header, and an attribute of the caller or the entry that doesn't exist. Which attribute the engine reaches first depends on the order of the conditions, so two policies with the same conditions in a different order can list an entry differently. Guard every attribute that the caller controls with `has`.

### Responses the policy leaves unchanged

The policy leaves the following responses unchanged:

* Responses with a non-2xx status.
* Responses with status `204`.
* For MCP lists, an upstream JSON-RPC error, which reaches the client as sent.

An empty list is returned without asking the PDP.

### Cache headers

When the policy rewrites a body or returns a failure response, it changes the cache headers that the caller receives, because the body now depends on the caller. The policy makes the following changes:

* It sets `Cache-Control` to `private, no-store`.
* It removes `ETag`, `Last-Modified`, `Surrogate-Control`, `CDN-Cache-Control`, and `Cloudflare-CDN-Cache-Control`.

## When the PDP can't answer

When the PDP is down, doesn't answer within **PDP timeout (ms)**, or hasn't loaded its policies yet, the policy can't know what to show. It doesn't return an empty list, and it doesn't return the full list. The caller gets an error instead:

| List | HTTP status | Body |
| --- | --- | --- |
| `MCP_TOOLS`, `MCP_PROMPTS`, `MCP_RESOURCES` | `200` | `{"jsonrpc":"2.0","id":2,"error":{"code":-32603,"message":"Authorization unavailable"}}` |
| `LLM_MODELS`, `CUSTOM` | `503` | `{"message":"Authorization unavailable","http_status_code":503}` |

MCP clients read errors from the `error` field of the response, so the MCP answer keeps status `200`. Other clients read the HTTP status, so they get `503`. To change the `503` body, add a response template for the `AUTHZ_LIST_FILTER_UNAVAILABLE` key.

While the PDP has no policies loaded yet, **Cold start** decides what the policy does. `DENY` answers with the error. `RETRY_THEN_DENY` retries within the budget, and then answers with the error. `PERMIT` returns the full list.

The same error answers a response that the policy can't read. The following responses are unreadable:

* A list that isn't at the expected path.
* A body with a `Content-Encoding` other than `identity`.
* A list of more than 1000 entries.
* A policy with an invalid path.

## Limits

The policy has the following limits:

* **Changes show on the next list request.** A client that already has the list doesn't get it again by itself.
* **Prompts and resources need the PEP policy too.** Put it on the `prompts/get` and `resources/read` flows. Otherwise a caller can still fetch a hidden prompt or resource by its name.
* **A list holds up to 1000 entries.** A longer list gets the error that [When the PDP can't answer](#when-the-pdp-cant-answer) describes.
* **Resumed MCP streams aren't filtered.** An MCP client can resume a stream with `GET` and `Last-Event-ID`. A flow on `tools/list` doesn't run on that `GET`, so a server that supports resumption can replay the unfiltered list. The PEP policy still checks every call.
* **A stream that only prepares a resume gets the error.** Some MCP servers answer with an event that has an ID and no data, close the stream, and send the list on the resumed `GET`. That list reaches the caller unfiltered, so the policy answers such a stream with the error instead.

## Decision records

Each entry of a list gets its own decision in the authorization decision records, and the decisions of one list share a batch ID. When the PDP can't answer, or **Cold start** is `PERMIT` and no policies are loaded, the list gets one decision for all its entries. For details, see [Decision records](../analytics-sent-to-control-plane.md).

## Configuration

The following table lists the configuration fields of the policy:

| Field | Default | Description |
|-------|---------|-------------|
| **List** | `MCP_TOOLS` | The list that the response holds: `MCP_TOOLS`, `MCP_PROMPTS`, `MCP_RESOURCES`, `LLM_MODELS`, or `CUSTOM` |
| **List path** | | A JSONPath to the list in the response, such as `$.items`. Only for `CUSTOM`, and required there |
| **Entry id path** | | The path to the ID inside each entry, such as `id`. Only for `CUSTOM`, and required there |
| **Entry attribute** | `authz.entry` | The context attribute that holds the ID of the current entry. Only for `CUSTOM` |
| **Entity kind** | | The kind that resolves entry IDs. Empty sends the bare ID. Only for `CUSTOM` |
| **Subject type** | | The entity type of the principal, such as `User` |
| **Subject expression** | | An expression that reads the principal ID, such as `{#request.headers['X-User'][0]}` |
| **Subject properties** | | Attribute name and expression pairs added to the principal |
| **Action expression** | | An expression that reads the action name, as in the PEP policy |
| **Action properties** | | Name and expression pairs added to `context` |
| **Resource type** | | The entity type of the resource, such as `MCPTool` |
| **Resource expression** | | An expression that reads the entry ID from the entry attribute |
| **Resource properties** | | Attribute name and expression pairs added to the resource |
| **Agent identity** | Off | Adds the calling agent from the access token to `context` |
| **Context** | | Name and expression pairs added to `context` |
| **Log decisions** | Off | Writes one log line for each entry |
| **Tracing span** | Off | Emits one tracing span for each list. Gateway tracing must be on |
| **Record subject id on span** | Off | Adds the subject ID to the span, which is personal data |
| **PDP timeout (ms)** | `1000` | How long the policy waits for the PDP to decide the whole list, between `1` and `10000` |
| **Cold start** | `DENY` | What the policy does while the PDP has no policies loaded: `DENY`, `RETRY_THEN_DENY`, or `PERMIT` |
| **Cold-start retry budget (ms)** | `1500` | How long `RETRY_THEN_DENY` keeps retrying, between `0` and `30000` |
| **Cold-start retry delay (ms)** | `200` | The wait between two retries, between `10` and `5000` |
