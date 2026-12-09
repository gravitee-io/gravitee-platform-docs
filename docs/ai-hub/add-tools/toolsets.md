---
hidden: true
noIndex: true
description: Group tools from any AI Hub MCP server into a toolset, give it to several access groups at once, and share it at its own MCP address.
---

<!-- Not tested against a live server: the test environment had no MCP server, so the pages for creating and editing toolsets were not opened. Everything on this page comes from the code. Test with a public MCP server before launch. -->

# Toolsets

A toolset is a named group of tools, taken from any of your [MCP servers](mcp-servers.md). Give a toolset to several access groups at once, so that you don't pick the same tools for each group. Each toolset also has its own MCP address.

## Prerequisites

* At least one [MCP server](mcp-servers.md).

## Create a toolset

1. Click **Toolsets**, and then click **Create toolset**.
2. In the **Name** field, enter a name, such as `GitHub read-only`.
3. Optional: Enter a description.
4. Under **Tools**, select the tools. To take a whole server, tick it. To also take the tools that the server adds later, select the **Whole server** option.
5. Click **Create toolset**.

Pick at least one tool. A tool that is **Gone** or **Disabled** can't be called until it's listed or turned on again.

## Give a toolset to access groups

Callers can use the tools of a toolset only through an access group.

1. Open the access group's tools.
2. Click **Start from a toolset**, and then select the toolsets.

A later change to the toolset reaches every access group that uses it.

## Use a toolset's address

A toolset is served at the MCP endpoint, followed by its path:

```
<AI_HUB_MCP_ENDPOINT>/<TOOLSET_PATH>
```

* `<AI_HUB_MCP_ENDPOINT>`: the MCP endpoint, shown on the **MCP servers** page.
* `<TOOLSET_PATH>`: the toolset's path, shown as **MCP URL** on its page.

At this address, a caller sees only the tools that are in the toolset and that their access groups give them. A client signs in with an AI Hub key, in the `Authorization` header.

## Change a toolset

1. Click **Toolsets**, and then click the toolset.
2. To change the tools, click **Choose tools**, make your changes, and then save.
3. To change its name, description, or path, click **Edit**.

Changing the path breaks the clients that use the current address. Use lowercase letters, digits, and dashes.

## Delete a toolset

1. Open the toolset's menu, and then click **Delete**.
2. Click **Delete toolset**.

You can't delete a toolset that an access group uses. Take it off those groups first. The tools stay on their servers.

## Verification

Connect a client to the toolset's address with a key from an access group that has the toolset. The client lists only the tools in the toolset.

## If a call is refused

<table><thead><tr><th width="360">Error</th><th>What to do</th></tr></thead><tbody><tr><td><code>AIHUB_TOOL_NOT_IN_TOOLSET</code></td><td>The tool isn't in this toolset. Add it, or use the main MCP endpoint.</td></tr><tr><td><code>AIHUB_TOOL_FORBIDDEN</code></td><td>The caller's access groups don't give this tool. Change the access group.</td></tr><tr><td><code>404</code></td><td>The toolset's path is wrong, or the toolset was deleted or renamed.</td></tr><tr><td><code>403</code> <code>You have no access group</code></td><td>Give the caller an access group.</td></tr></tbody></table>

## Next steps

* [Add an MCP server](mcp-servers.md).
* [Create an API key](../control-access/api-keys.md).
