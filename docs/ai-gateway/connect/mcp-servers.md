---
description: >-
  Add MCP servers to AI Gateway so that apps and agents get all their tools from
  one endpoint, and control which tools each person can use.
noIndex: false
---

# Register MCP servers

An MCP server is a remote server that offers tools to apps and agents. When you add one, AI Gateway lists its tools, and serves the tools of all your servers from one MCP endpoint. Each caller sees only the tools that their access groups give them.

{% hint style="info" %}
MCP servers are an Enterprise feature. They are not available in the Free tier. To get access, [see AI Gateway pricing](https://www.gravitee.io/pricing/ai-gateway).
{% endhint %}

## Overview

Add a remote MCP server, and AI Gateway lists its tools. Apps and agents then get the tools of all your servers from one MCP endpoint. Use this page when you want apps and agents to use tools through AI Gateway. To share the same tools with several access groups, see [Group tools into toolsets](toolsets.md). For the keys that apps send, see [Issue API keys](../control/api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* A remote MCP server that supports Streamable HTTP. AI Gateway doesn't support private or local addresses, or redirects.
* For a server that needs authentication, a credential of a matching type, such as a bearer token, an API key, or basic authentication.

## Add an MCP server

1. Click **Tools**.
2. Click **MCP servers**.
3. Click **Add MCP server**.
4. In the **Name** field, enter a name, such as `GitHub`.
5. In the **Server URL** field, enter the server's address.
6. In the **Authentication** field, select how AI Gateway signs in to the server.
7.  If you selected **None**, skip the credential field. Otherwise, select or create a credential if prompted.

    <figure><img src="../.gitbook/assets/mcp-add-server.png" alt="Add an MCP server panel with the name, server URL, authentication, and tool name prefix."><figcaption></figcaption></figure>
8. Optional: Turn off **Prefix its tool names with the server name**. When it's enabled, callers see `github_create_issue` instead of `create_issue`.
9. Click **Add server**.

When you add the server, AI Gateway connects to it and lists its tools.

{% hint style="info" %}
* **`Endpoint must not point to a private or loopback address`.** Use a public address. AI Gateway doesn't reach a server on a private network or on `localhost`.
* **`Endpoint host does not resolve`.** Check the address for typos.
* **`the MCP server at <URL> refused the credentials it was listed with; check its authentication`.** Check the authentication and the credential.
* **A tool name is already taken.** Turn on the prefix, or give the other tool an alias.
{% endhint %}

## Authentication

The following table lists the ways that AI Gateway can sign in to the server:

<table><thead><tr><th width="220">Option</th><th>What AI Gateway sends</th></tr></thead><tbody><tr><td><strong>None</strong></td><td>No credentials.</td></tr><tr><td><strong>Bearer token</strong></td><td>The token of a credential, with each call.</td></tr><tr><td><strong>API key</strong></td><td>The key of a credential, in the header that the credential names.</td></tr><tr><td><strong>Basic</strong></td><td>The user name and password of a credential.</td></tr><tr><td><strong>Per-user OAuth</strong></td><td>A token for each user, who signs in to the server once.</td></tr><tr><td><strong>Token exchange</strong></td><td>A token that AI Gateway gets in exchange for the caller's sign-in token.</td></tr></tbody></table>

AI Gateway never shows a secret. To change the authentication later, open the server's menu in the list, and then click **Edit authentication**.

## Manage the tools of a server

Click **Tools**, click **MCP servers**, and then click a server to see its tools. Each tool has the following settings:

* **Enabled**. Turn a tool off to stop callers from using it.
* **Alias**. This is the name that callers see, instead of the name that the server gives. An alias uses 1 to 64 letters, digits, underscores, or dashes, and replaces the whole name, including the prefix.
* **Callers see**. This is the final name of the tool.

If you rename a tool, apps and agents that use the old name stop working. Click **Save aliases** to save.

## Refresh the tools

AI Gateway lists a server's tools when you add it, and checks it again from time to time. It doesn't serve changes until you accept them.

1. Click **Tools**.
2. Click **MCP servers**.
3. Open the server's menu.
4. Click **Refresh tools**.
5. If the refresh finds changes, click **Review changes**.
6. Read the changes: added, changed, restored, and removed tools. A tool's description is what the model reads.
7. Click **Accept**, followed by the number of changes.

Callers keep the tools as served until you accept. A tool that the server no longer lists stays in AI Gateway marked as **Gone**, and nobody can call it. To drop it, click **Forget**, and then click **Forget tool**.

## Give people access to tools

Callers see a tool only when an access group gives it to them. Put tools in a [toolset](toolsets.md) to give them to several access groups at once.

## Remove a server

1. Click **Tools**.
2. Click **MCP servers**.
3. Open the server's menu.
4. Click **Remove server**.
5. Review which access groups and toolsets lose tools.
6. Click **Remove server**.

You can't undo this. To change a server's address, remove it and add it again.

## Verification

To verify that the server works, follow these steps:

1. Click **Tools**.
2. Click **MCP servers**.
3. Check that the server appears with the number of tools that it serves.
4. Connect a client to the address in the **MCP endpoint** card, with an AI Gateway key in the `Authorization` header. The **Tools** row of the **Connect an app** card on **Overview** shows the same address.
5. Check that the client lists the tools that its access groups give it.

### Verify a server that needs no credentials

For example, add [Bitpont's hosted MCP server](https://www.bitpont.com/help/ai-agents/connect-bitpont-mcp/) with `https://www.bitpont.com/api/v1/mcp` as the **Server URL** and **None** as the **Authentication** option. **None** applies only to the connection from AI Gateway to the server. Your client still needs its AI Gateway key.

Give a test access group only the `bitpont_getToolSchema` tool. From a client with that group, call the tool by the name under **Callers see**, including any prefix, with `{"name":"liquidity-v4.pool"}`. The response describes the pool inputs, including `token0`, `token1`, and `fee`, without querying a pool.

## Next steps

Continue with one of the following tasks:

* [Group tools into a toolset](toolsets.md)
* [Review tool calls](../observe/activity.md)
