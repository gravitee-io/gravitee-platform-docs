---
hidden: true
noIndex: true
description: Create AI Gateway access groups to choose the models and tools that users, agents, and teams use. Give a group to people, change it, or delete it.
---

# Manage access groups

An access group is a list of models and tools. Give it to users, agents, or teams. They use what the lists give them, and AI Gateway refuses everything else.

<figure><img src="../.gitbook/assets/access-groups.png" alt="Access groups page listing an access group with its models, tools, and who it is given to."><figcaption>Each row is one access group.</figcaption></figure>

## Overview

* **Outcome.** An access group that gives chosen models and tools to chosen users, agents, or teams.
* **Use this when.** Someone needs a model or a tool, or you want to limit what they use.
* **Not covered here.** For related tasks, see [Manage users and agents](users-and-agents.md), [Manage teams](teams.md), and [Manage API keys](api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* At least one [connected model](../add-models/connected-models.md). To give tools, add an [MCP server](../add-tools/mcp-servers.md).

## How access groups work

The following points describe how access groups work:

* A user or agent has the groups that you give them, plus the groups of their team. They get everything that those groups give together.
* A user or agent with no access group has no access. AI Gateway refuses every call.
* A key limited to some access groups uses only those. See [Manage API keys](api-keys.md).
* A group gives nothing until you add models or tools.
* A virtual model that you give doesn't give the models behind it by name.
* A model that you connect later isn't given to a group, unless the group gives **All models**.

## Create an access group

1. Click **Access groups**.
2. Click **Create access group**.
3. In the **Name** field, enter a name, such as `Support models`.
4. Optional: Enter a description.
5. Click **Next: models**.
6. Choose the models:
   * To give every connected model and virtual model, including those that you add later, turn on **All models**.
   * To give some, tick the virtual models and connected models. To tick all models of a connection, tick the connection's name.

    <figure><img src="../.gitbook/assets/access-group-create.png" alt="Models step of the Create access group page with the All models switch, virtual models, and connected models grouped by connection."><figcaption></figcaption></figure>
7. Click **Next: tools**.
8. Tick the tools. People with the group see only the tools that you tick:
   * To give every tool of every server, including those that you add later, turn on **All tools**.
   * To give a whole toolset, click **Start from a toolset**, and then select it.
   * To follow a server as it changes, tick **Also give new tools when** followed by the server name **adds them**.
9. Click **Next: review**.
10. Click **Create access group**.

A call that names a model that the group doesn't give is refused.

{% hint style="info" %}
Prefer virtual models. When a provider drops a model, the virtual model changes and the group keeps it, while a single model is taken off the group.
{% endhint %}

{% hint style="warning" %}
A group that gives no models and no tools gives nothing. Every call from someone with only that group is refused. Add models and tools later.
{% endhint %}

AI Gateway then opens **Who has access**, to give the group out.

## Give an access group to people

1. Click **Access groups**.
2. Open the access group's menu.
3. Click **Who has access**.

    <figure><img src="../.gitbook/assets/access-group-members.png" alt="Who has access page of an access group, with the Add people and Give to a team buttons and a list of who has it."><figcaption></figcaption></figure>
4. Choose how to give the group:
   * To give it to users and agents, click **Add people**, select them, and confirm.
   * To give it to a team, click **Give to a team**, select the teams, and confirm. Its members get it, and so do people who join later.

To give a group at the same time, choose it when you [add a user or agent](users-and-agents.md#add-a-user-or-agent) or [create a team](teams.md#create-a-team). AI Gateway applies the change on the next call.

{% hint style="info" %}
* **`403` `Your access groups do not include this model`.** The caller has no access group that gives the model. Give the caller a group that includes it.
* **`Call tool '<TOOL_NAME>' is not authorized.`** The caller's access groups don't give the tool named in the message. Give the caller a group that includes it.
{% endhint %}

## Take an access group from someone

1. Open the access group's **Who has access** page.
2. Open the person's menu.
3. Click **Take it from** followed by their name.
4. Confirm.

The confirmation lists the models and tools that they lose. If they have the group through their team, they keep it. To take it from a team, click **Take it from team** followed by the team's name. Its members lose it, unless they also have it directly.

## Change an access group

1. Click **Access groups**.
2. Click the access group.
3. Open **Models**, **Tools**, or **General**.
4. Make your changes. In **Models**, click **Edit** first.
5. Click **Save**.

AI Gateway applies the change on the next call, for everyone who has the group.

## Delete an access group

AI Gateway deletes a group only when nobody has it. Take it from its teams, users, agents, keys, and rules first. Its models and tools stay.

1. Click **Access groups**.
2. Open the access group's menu.
3. Click **Delete…**.
4. Click **Delete access group**.

If the group is in use, AI Gateway lists who has it and doesn't delete it.

## Verification

To verify that the access group works, follow these steps:

1. Click **Access groups**.
2. Check that the group appears with its models and tools. A group that nobody has shows **Nobody** under **Given to**.
3. Send a request for one of its models with a key of someone who has the group.
4. Check that the response contains an answer.

## Next steps

* [Create an API key](api-keys.md)
* [Group users into teams](teams.md)
