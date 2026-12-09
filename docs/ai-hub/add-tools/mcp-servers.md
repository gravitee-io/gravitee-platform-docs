---
hidden: true
noIndex: true
description: Add MCP servers to AI Hub so that your apps and agents get the tools of all of them from one endpoint, and control which tools each person can use.
---

<!-- Not tested against a live server: the test environment refuses plain HTTP and private addresses, and no public MCP server was available. The form and labels come from the console, and the rest comes from the code. Test with a public MCP server before launch. -->

# MCP servers

An MCP server is a remote server that offers tools to apps and agents. When you add one, AI Hub lists its tools, and serves the tools of all your servers from one MCP endpoint. Each caller sees only the tools that their access groups give them.

## Prerequisites

* A remote MCP server that supports Streamable HTTP, with a public HTTPS address. AI Hub doesn't support plain HTTP, private or local addresses, or redirects.
* For a server that needs authentication, a credential of a matching type, such as a bearer token, an API key, or basic authentication.

## Add an MCP server

1. Click **MCP servers**, and then click **Add MCP server**.
2. In the **Name** field, enter a name, such as `GitHub`.
3. In the **Server URL** field, enter the server's address.
4. In the **Authentication** field, select how AI Hub signs in to the server, and then select a credential.

   <figure><img src="../.gitbook/assets/mcp-add-server.png" alt="Add an MCP server panel with the name, server URL, authentication, and tool name prefix"><figcaption></figcaption></figure>

5. Optional: Turn off **Prefix its tool names with the server name**. When it's on, callers see `github_create_issue` instead of `create_issue`.
6. Click **Add server**.

Adding the server connects to it and lists its tools. If AI Hub can't connect, or a tool name is already taken, nothing is saved, and you can correct the fields.

## Authentication

<table><thead><tr><th width="220">Option</th><th>What AI Hub sends</th></tr></thead><tbody><tr><td><strong>None</strong></td><td>No credentials.</td></tr><tr><td><strong>Bearer token</strong></td><td>The token of a credential, with each call.</td></tr><tr><td><strong>API key</strong></td><td>The key of a credential, in the header that the credential names.</td></tr><tr><td><strong>Basic</strong></td><td>The user name and password of a credential.</td></tr><tr><td><strong>Per-user OAuth</strong></td><td>A token for each user, who signs in to the server once.</td></tr><tr><td><strong>Token exchange</strong></td><td>A token that AI Hub gets in exchange for the caller's sign-in token.</td></tr></tbody></table>

AI Hub never shows a secret. To change the authentication later, open the server's menu, and then click **Edit authentication**.

## Manage the tools of a server

Click a server to see its tools.

* **Enabled**: turn a tool off to stop callers from using it.
* **Alias**: the name that callers see, instead of the name that the server gives. An alias uses 1 to 64 letters, digits, underscores, or dashes, and replaces the whole name, including the prefix.
* **Callers see**: the final name of the tool.

If you rename a tool, apps and agents that use the old name stop working. Click **Save aliases** to save.

## Refresh the tools

AI Hub lists a server's tools when you add it, and checks it again from time to time. It doesn't serve changes until you accept them.

1. Open the server's menu, and then click **Refresh tools**. If a refresh finds changes, click **Review changes**.
2. Read the changes: added, changed, restored, and removed tools. A tool's description is what the model reads.
3. Click **Accept**, followed by the number of changes.

Callers keep the tools as served until you accept. A tool that the server no longer lists stays in AI Hub marked as **Gone**, and nobody can call it. To drop it, click **Forget**.

## Give people access to tools

Callers see a tool only when an access group gives it to them. Put tools in a [toolset](toolsets.md) to give them to several access groups at once.

## Remove a server

1. Open the server's menu, and then click **Remove server**.
2. Review which access groups and toolsets lose tools.
3. Click **Remove server**.

You can't undo this. To change a server's address, remove it and add it again.

## Verification

The server appears with the number of tools that it serves. A client that connects to the **MCP endpoint** shown on the page, with an AI Hub key, lists the tools that its access groups give it.

## If AI Hub can't add the server

<table><thead><tr><th width="360">Message</th><th>What to do</th></tr></thead><tbody><tr><td><code>url must be an https URL</code></td><td>Use an <code>https://</code> address.</td></tr><tr><td><code>Endpoint must not point to a private or loopback address</code></td><td>Use a public address. AI Hub can't reach a server on a private network or on <code>localhost</code>.</td></tr><tr><td><code>Cannot resolve endpoint host</code></td><td>Check the address for typos.</td></tr><tr><td>The server refused the credentials</td><td>Check the authentication and the credential.</td></tr><tr><td>A tool name is already taken</td><td>Turn on the prefix, or give the other tool an alias.</td></tr><tr><td>Found 0 tools</td><td>The server doesn't offer tools over this connection. Check that it supports Streamable HTTP.</td></tr></tbody></table>

If the server redirects to another address, use the final address.

## Next steps

* [Group tools into a toolset](toolsets.md).
* [Review tool calls](../observe/activity.md).
