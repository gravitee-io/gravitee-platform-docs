---
description: >-
  Group people and agents into AI Gateway teams to give them the same access to
  models and tools, share one budget, and set a spending limit per member.
noIndex: false
---

# Organize teams

A team gives several users and agents the same access at once. It also has one budget that the team shares, and a budget for each member. A user or agent belongs to only one team.

<figure><img src="../.gitbook/assets/teams.png" alt="Teams page listing a team with its members, access groups, and budgets."><figcaption><p>Each row is one team.</p></figcaption></figure>

## Overview

A team gives several users and agents the same access at once. Members share the team's access and budget, and each member also has a budget of their own. Use this page when several users and agents need the same access. To add the members, see [Add users and agents](users-and-agents.md). To limit spend, see [Set budgets](../spend/budgets.md).

## Create a team

1. Click **Access**.
2. Click **Teams**.
3. Click **Create team**.
4. In the **Name** field, enter a name.
5. Optional: In the **Description (optional)** field, enter a description.
6. Optional: In the **Access groups (optional)** field, select the access groups that every member gets.
7. Leave **Who gets in** set to **People already added only**.
8. Click **Create team**.

AI Gateway then opens the team's **Overview** page.

## Add members

1. Click **Access**.
2. Click **Teams**.
3. Open the team's menu.
4. Click **Add people…**.
5. Select the users and agents to add. To create one, click **Add someone new**.
6. Click **Add**, followed by the number of members.

If you add someone who is in another team, they move to this one and lose the access that the other team gave them. They keep the access groups that you gave them directly.

## What members get

Open a team to see its members, access, budgets, and spend this month.

<figure><img src="../.gitbook/assets/team-overview.png" alt="Team overview with requests, tokens, spend, budgets, access groups, and members."><figcaption><p>The team overview shows its members, access, budgets, and spend.</p></figcaption></figure>

A team sets the following for its members:

* **Access**. Members use the team's access groups, plus their own.
* **Team budget**. This is one amount that all members share.
* **Budget per member**. This is each member's limit. A budget set on the user or agent replaces it.

AI Gateway refuses a request that exceeds any budget that applies to it. To set team budgets, see [Budgets](../spend/budgets.md).

## Remove a member

1. Click **Access**.
2. Click **Teams**.
3. Click the team.
4. Click **Members**.
5. Open the member's menu.
6. Click **Remove from** followed by the team name.
7. Click **Remove from** followed by the team name again, to confirm.

They stay in AI Gateway without a team. Their keys keep working with the access that they still have. If nothing is left, they can't call anything until you give them access.

## Delete a team

You can delete a team only when it has no members and no admission rules send callers to it. Remove the members or move them to another team first.

1. Click **Access**.
2. Click **Teams**.
3. Open the team's menu.
4. Click **Delete…**.
5. Click **Delete team**.

The team's budgets are deleted with it. You can't undo this.

{% hint style="info" %}
* **The team can't be deleted yet.** The team still has members or admission rules. Move the members, remove the rules, and then delete the team.
* **The delete is refused.** Check whether a [routing strategy](../routing/routing-strategies.md) uses the team in its activation. Change the strategy first.
{% endhint %}

## Verification

To verify that the team is created, follow these steps:

1. Click **Access**.
2. Click **Teams**.
3. Check that the team appears in the list with its number of members.

## Next steps

Continue with one of the following tasks:

* [Set a budget](../spend/budgets.md)
* [Review usage](../spend/usage.md)
