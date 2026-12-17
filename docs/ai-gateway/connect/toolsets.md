---
description: >-
  Group tools from any AI Gateway MCP server into a toolset, give it to several
  access groups at once, and share it at its own MCP address.
noIndex: false
---

# Group tools into toolsets

A toolset is a named group of tools, taken from any of your [MCP servers](mcp-servers.md). Give a toolset to several access groups at once, so that you don't pick the same tools for each group. Each toolset also has its own MCP address.

{% hint style="info" %}
Toolsets are an Enterprise feature. They are not available in the Free tier. To get access, [see AI Gateway pricing](https://www.gravitee.io/pricing/ai-gateway).
{% endhint %}

## Overview

A toolset saves you from picking the same tools for each access group. Use this page when several access groups need the same tools. To add the servers that the tools come from, see [Register MCP servers](mcp-servers.md). For the keys that apps send, see [Issue API keys](../control/api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* At least one [MCP server](mcp-servers.md).

## Create a toolset

1. Click **Tools**.
2. Click **Toolsets**.
3. Click **Create toolset**.
4. In the **Name** field, enter a name, such as `GitHub read-only`.
5. Optional: Enter a description.
6. In the **Tools** section, select the tools.
7. Optional: To include every tool of a server, select the server.
8. Optional: To also include the tools that the server adds later, select the **Whole server** option, which reads **Whole server: also take the tools** followed by the server's name and **adds later**.
9. Click **Create toolset**.

Select at least one tool. A tool that is **Gone** or **Disabled** can't be called until it's listed or enabled again.

## Give a toolset to access groups

Callers get the tools of a toolset only through an access group.

1. Click **Access**.
2. Click **Access groups**.
3. Click the group.
4. Click the **Tools** tab.
5. Click **Start from a toolset**.
6. Select the toolsets.
7. Click **Use**, followed by the number of toolsets.
8. Click **Save**.

A later change to the toolset reaches every access group that uses it.

## Use a toolset's address

A toolset is served at the MCP endpoint, followed by its path:

```
<MCP_ENDPOINT>/<TOOLSET_PATH>
```

To find the full address, open the toolset. The **Details** card shows it as **MCP URL**.

At this address, a caller sees only the tools that are in the toolset and that their access groups give them. A client signs in with an AI Gateway key, in the `Authorization` header.

## Change a toolset

Choose one of the following actions:

* To change the tools, click **Tools**, click **Toolsets**, click the toolset, click **Choose tools**, make your changes, and then click **Save**.
* To change its name, description, or path, click **Edit** on the toolset page, make your changes, and then click **Save**.

If you change the path, the clients that use the current address stop working. A path uses lowercase letters, digits, and dashes.

## Delete a toolset

1. Click **Tools**.
2. Click **Toolsets**.
3. Click **Actions for** the toolset, and then click **Delete**.
4. Click **Delete toolset**.

Deletion is refused while an access group uses the toolset. Take it off those groups first. The tools stay on their servers.

## Verification

To verify that the toolset works, follow these steps:

1. Connect a client to the toolset's address with a key from an access group that has the toolset.
2. Check that the client lists only the tools in the toolset.

{% hint style="info" %}
* **`Call tool '<TOOL_NAME>' is not authorized.`** The message gives the reason. Add the tool to the toolset, or change the access group.
* **`This hub has no toolset at this URL`.** The toolset's path is wrong, or the toolset was deleted.
* **`You have no access group: ask an admin to give you one`.** Give the caller an access group.
* **`Your key is limited to access groups you no longer have`.** Give the key's user or agent an access group again, or create a new key.
{% endhint %}

## Next steps

Continue with one of the following tasks:

* [Add an MCP server](mcp-servers.md)
* [Create an API key](../control/api-keys.md)
