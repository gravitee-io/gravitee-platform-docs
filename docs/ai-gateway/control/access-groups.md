---
description: >-
  Create AI Gateway access groups to choose the models and tools that users,
  agents, and teams use. Give a group to people, change it, or delete it.
noIndex: true
---

# Manage access groups

An access group is a list of models and tools. Give it to users, agents, or teams. They use what the lists give them, and AI Gateway refuses everything else.

<figure><img src="../.gitbook/assets/access-groups.png" alt="Access groups page listing an access group with its models, tools, and who it is given to."><figcaption><p>Each row is one access group.</p></figcaption></figure>

## Overview

An access group is the only way anyone gets a model or a tool. Use this page when someone needs a model or a tool, or when you want to limit what they use. To add the people and bots that receive a group, see [Manage users and agents](users-and-agents.md) and [Manage teams](teams.md). For the keys that apps send, see [Manage API keys](api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* At least one [connected model](../connect/connected-models.md). To give tools, add an [MCP server](../connect/mcp-servers.md).

## How access groups work

The following points describe how access groups work:

* A user or agent has the groups that you give them, plus the groups of their team. They get everything that those groups give together.
* A user or agent with no access group has no access. AI Gateway refuses every call.
* A key limited to some access groups uses only those. See [Manage API keys](api-keys.md).
* A group gives nothing until you add models or tools.
* A virtual model that you give doesn't give the models behind it by name.
* A model that you connect later isn't given to a group, unless the group gives **All models**.

## Create an access group

To create an access group, complete the following steps:

1. [Name the group](access-groups.md#name-the-group)
2. [Choose the models](access-groups.md#choose-the-models)
3. [Choose the tools](access-groups.md#choose-the-tools)

### Name the group

Complete the following steps:

1. Click **Access**.
2. Click **Access groups**.
3. Click **Create access group**.
4. In the **Name** field, enter a name, such as `Support models`.
5. Optional: In the **Description (optional)** field, enter a description.
6. Click **Next: models**.

### Choose the models

Complete one of the following actions:

* To give every connected model and virtual model, including those that you add later, turn on **All models**.
* To give some, select the virtual models and connected models. To select all models of a connection, select the connection's name.

<figure><img src="../.gitbook/assets/access-group-create.png" alt="Models step of the Create access group page with the All models switch, virtual models, and connected models grouped by connection."><figcaption></figcaption></figure>

Then click **Next: tools**.

{% hint style="info" %}
Prefer virtual models. When a provider drops a model, the virtual model changes and the group keeps it, while a single model is taken off the group.
{% endhint %}

### Choose the tools

People with the group see only the tools that you select. Complete one of the following actions:

* To give every tool of every server, including those that you add later, turn on **All tools**.
* To give a whole toolset, click **Start from a toolset**, select it, and then click **Use**, followed by the number of toolsets.
* To follow a server as it changes, select **Also give new tools when** followed by the server name and **adds them**.

Then complete the following steps:

1. Click **Next: review**.
2. Click **Create access group**.

A call that names a model that the group doesn't give is refused.

{% hint style="warning" %}
A group that gives no models and no tools gives nothing. Every call from someone with only that group is refused. Add models and tools later.
{% endhint %}

AI Gateway then opens **Who has access**, to give the group out.

## Give an access group to people

1. Click **Access**.
2. Click **Access groups**.
3. Open the access group's menu.
4.  Click **Who has access**.

    <figure><img src="../.gitbook/assets/access-group-members.png" alt="Who has access page of an access group, with the Add people and Give to a team buttons and a list of who has it."><figcaption></figcaption></figure>
5. Choose how to give the group:
   * To give it to users and agents, click **Add people**, select them, and then click **Add people** again.
   * To give it to a team, click **Give to a team**, select the teams, and then click **Give to a team** again. Its members get it, and so do people who join later.

To give a group at the same time, choose it when you [add a user or agent](users-and-agents.md#add-a-user-or-agent) or [create a team](teams.md#create-a-team). AI Gateway applies the change on the next call.

## Take an access group from someone

1. Open the access group's **Who has access** page.
2. Open the person's menu.
3. Click **Take it from** followed by their name.
4. Click **Take it from** followed by their name again, to confirm.

The confirmation lists the models and tools that they lose. If they have the group through their team, they keep it. To take it from a team, click **Take it from team** followed by the team's name. Its members lose it, unless they also have it directly.

## Change an access group

1. Click **Access**.
2. Click **Access groups**.
3. Click the access group.
4. Open **Models**, **Tools**, or **General**.
5. Make your changes. In **Models**, click **Edit** first.
6. Click **Save**.

AI Gateway applies the change on the next call, for everyone who has the group.

## Delete an access group

AI Gateway deletes a group only when nobody has it. Take it from its teams, users, agents, keys, and rules first. The models and MCP servers stay.

1. Click **Access**.
2. Click **Access groups**.
3. Open the access group's menu.
4. Click **Delete…**.
5. Click **Delete access group**.

If the group is in use, the dialog lists who has it and the **Delete access group** button is unavailable. To see who has it, click **See who has access**.

## Verification

To verify that the access group works, follow these steps:

1. Click **Access**.
2. Click **Access groups**.
3. Check that the group appears with its models and tools. A group that nobody has shows **Nobody** under **Given to**.
4. Send a request for one of its models with a key of someone who has the group.
5. Check that the response contains an answer.

{% hint style="info" %}
* **`Your access groups do not include this model`.** The caller has no access group that gives the model. Give the caller a group that includes it.
* **`Call tool '<TOOL_NAME>' is not authorized: none of your access groups gives this tool.`** Give the caller a group that includes the tool named in the message.
{% endhint %}

## Next steps

Continue with one of the following tasks:

* [Create an API key](api-keys.md)
* [Group users into teams](teams.md)
