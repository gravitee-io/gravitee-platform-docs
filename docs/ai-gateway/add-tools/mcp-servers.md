---
hidden: true
noIndex: true
description: Add MCP servers to AI Gateway so that your apps and agents get the tools of all of them from one endpoint, and control which tools each person can use.
---

# Manage MCP servers

An MCP server is a remote server that offers tools to apps and agents. When you add one, AI Gateway lists its tools, and serves the tools of all your servers from one MCP endpoint. Each caller sees only the tools that their access groups give them.

## Overview

* **Outcome.** AI Gateway lists the tools of a remote MCP server and serves them from one MCP endpoint.
* **Use this when.** You want apps and agents to use tools through AI Gateway.
* **Not covered here.** For related tasks, see [Manage toolsets](toolsets.md) and [Manage API keys](../control-access/api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* A remote MCP server that supports Streamable HTTP, with a public HTTPS address. AI Gateway doesn't support plain HTTP, private or local addresses, or redirects.
* For a server that needs authentication, a credential of a matching type, such as a bearer token, an API key, or basic authentication.

## Add an MCP server

1. Click **MCP servers**.
2. Click **Add MCP server**.
3. In the **Name** field, enter a name, such as `GitHub`.
4. In the **Server URL** field, enter the server's address.
5. In the **Authentication** field, select how AI Gateway signs in to the server.
6. Select a credential.

    <figure><img src="../.gitbook/assets/mcp-add-server.png" alt="Add an MCP server panel with the name, server URL, authentication, and tool name prefix."><figcaption></figcaption></figure>

7. Optional: Turn off **Prefix its tool names with the server name**. When it's enabled, callers see `github_create_issue` instead of `create_issue`.
8. Click **Add server**.

When you add the server, AI Gateway connects to it and lists its tools. If AI Gateway can't connect, or a tool name is already taken, nothing is saved. Correct the fields and try again.

{% hint style="info" %}
* **`url must be an https URL`.** Use an `https://` address.
* **`Endpoint must not point to a private or loopback address`.** Use a public address. AI Gateway can't reach a server on a private network or on `localhost`.
* **`Cannot resolve endpoint host`.** Check the address for typos.
* **The server refused the credentials.** Check the authentication and the credential.
* **A tool name is already taken.** Turn on the prefix, or give the other tool an alias.
* **Found 0 tools.** The server doesn't offer tools over this connection. Check that it supports Streamable HTTP.
{% endhint %}

If the server redirects to another address, use the final address.

## Authentication

The following table lists the ways that AI Gateway can sign in to the server:

<table>
    <thead>
        <tr>
            <th width="220">Option</th>
            <th>What AI Gateway sends</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>None</strong></td>
            <td>No credentials.</td>
        </tr>
        <tr>
            <td><strong>Bearer token</strong></td>
            <td>The token of a credential, with each call.</td>
        </tr>
        <tr>
            <td><strong>API key</strong></td>
            <td>The key of a credential, in the header that the credential names.</td>
        </tr>
        <tr>
            <td><strong>Basic</strong></td>
            <td>The user name and password of a credential.</td>
        </tr>
        <tr>
            <td><strong>Per-user OAuth</strong></td>
            <td>A token for each user, who signs in to the server once.</td>
        </tr>
        <tr>
            <td><strong>Token exchange</strong></td>
            <td>A token that AI Gateway gets in exchange for the caller's sign-in token.</td>
        </tr>
    </tbody>
</table>

AI Gateway never shows a secret. To change the authentication later, open the server's menu, and then click **Edit authentication**.

## Manage the tools of a server

Click a server to see its tools. Each tool has the following settings:

* **Enabled**. Turn a tool off to stop callers from using it.
* **Alias**. This is the name that callers see, instead of the name that the server gives. An alias uses 1 to 64 letters, digits, underscores, or dashes, and replaces the whole name, including the prefix.
* **Callers see**. This is the final name of the tool.

If you rename a tool, apps and agents that use the old name stop working. Click **Save aliases** to save.

## Refresh the tools

AI Gateway lists a server's tools when you add it, and checks it again from time to time. It doesn't serve changes until you accept them.

1. Open the server's menu.
2. Click **Refresh tools**. If a refresh finds changes, click **Review changes**.
3. Read the changes: added, changed, restored, and removed tools. A tool's description is what the model reads.
4. Click **Accept**, followed by the number of changes.

Callers keep the tools as served until you accept. A tool that the server no longer lists stays in AI Gateway marked as **Gone**, and nobody can call it. To drop it, click **Forget**.

## Give people access to tools

Callers see a tool only when an access group gives it to them. Put tools in a [toolset](toolsets.md) to give them to several access groups at once.

## Remove a server

1. Open the server's menu.
2. Click **Remove server**.
3. Review which access groups and toolsets lose tools.
4. Click **Remove server**.

You can't undo this. To change a server's address, remove it and add it again.

## Verification

To verify that the server works, follow these steps:

1. Click **MCP servers**.
2. Check that the server appears with the number of tools that it serves.
3. Connect a client to the **MCP endpoint** shown on the page, with an AI Gateway key.
4. Check that the client lists the tools that its access groups give it.

{% hint style="info" %}
**`404` `This hub only accepts API keys`.** The AI Gateway has no identity provider, so it takes only API keys. Connect the client with an AI Gateway key in the `Authorization` header.
{% endhint %}

## Next steps

* [Group tools into a toolset](toolsets.md)
* [Review tool calls](../observe/activity.md)
