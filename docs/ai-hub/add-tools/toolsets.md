---
hidden: true
noIndex: true
description: Group tools from any AI Hub MCP server into a toolset, give it to several access groups at once, and share it at its own MCP address.
---

# Manage toolsets

A toolset is a named group of tools, taken from any of your [MCP servers](mcp-servers.md "mention"). Give a toolset to several access groups at once, so that you don't pick the same tools for each group. Each toolset also has its own MCP address.

## Overview

* **Outcome.** A named group of tools that you give to access groups.
* **Use this when.** Several access groups need the same tools.
* **Not covered here.** For related tasks, see [Manage MCP servers](mcp-servers.md "mention") and [Manage API keys](../control-access/api-keys.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* At least one [MCP server](mcp-servers.md "mention").

## Create a toolset

1. Click **Toolsets**.
2. Click **Create toolset**.
3. In the **Name** field, enter a name, such as `GitHub read-only`.
4. Optional: Enter a description.
5. Under **Tools**, select the tools.
6. Optional: To include every tool of a server, select the server.
7. Optional: To also include the tools that the server adds later, select the **Whole server** option.
8. Click **Create toolset**.

Select at least one tool. A tool that is **Gone** or **Disabled** can't be called until it's listed or enabled again.

## Give a toolset to access groups

Callers get the tools of a toolset only through an access group.

1. Open the access group's tools.
2. Click **Start from a toolset**.
3. Select the toolsets.

A later change to the toolset reaches every access group that uses it.

## Use a toolset's address

A toolset is served at the MCP endpoint, followed by its path:

```text
<AI_HUB_MCP_ENDPOINT>/<TOOLSET_PATH>
```

Replace the following placeholders:

* `<AI_HUB_MCP_ENDPOINT>`. This is the MCP endpoint, shown on the **MCP servers** page.
* `<TOOLSET_PATH>`. This is the toolset's path, shown as **MCP URL** on its page.

At this address, a caller sees only the tools that are in the toolset and that their access groups give them. A client signs in with an AI Hub key, in the `Authorization` header.

## Change a toolset

1. Click **Toolsets**.
2. Click the toolset.
3. To change the tools, click **Choose tools**.
4. Make your changes.
5. Click **Save**.
6. To change its name, description, or path, click **Edit**.

If you change the path, the clients that use the current address stop working. A path uses lowercase letters, digits, and dashes.

## Delete a toolset

1. Open the toolset's menu.
2. Click **Delete**.
3. Click **Delete toolset**.

You can't delete a toolset that an access group uses. Take it off those groups first. The tools stay on their servers.

## Verification

To verify that the toolset works, follow these steps:

1. Connect a client to the toolset's address with a key from an access group that has the toolset.
2. Check that the client lists only the tools in the toolset.

## If a call is refused

The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="360">Error</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>AIHUB_TOOL_NOT_IN_TOOLSET</code></td>
            <td>The tool isn't in this toolset. Add it, or use the main MCP endpoint.</td>
        </tr>
        <tr>
            <td><code>AIHUB_TOOL_FORBIDDEN</code></td>
            <td>The caller's access groups don't give this tool. Change the access group.</td>
        </tr>
        <tr>
            <td><code>404</code></td>
            <td>The toolset's path is wrong, or the toolset was deleted or renamed.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>You have no access group</code></td>
            <td>Give the caller an access group.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Add an MCP server](mcp-servers.md "mention")
* [Create an API key](../control-access/api-keys.md "mention")
