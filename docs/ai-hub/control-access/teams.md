---
hidden: true
noIndex: true
description: Group people and agents into AI Hub teams to give them the same access to models and tools, share one budget, and set a spending limit per member.
---

# Manage teams

A team gives several users and agents the same access at once. It also has one budget that the team shares, and a budget for each member. A user or agent belongs to only one team.

<figure><img src="../.gitbook/assets/teams.png" alt="Teams page listing a team with its members, access groups, and budgets."><figcaption>Each row is one team.</figcaption></figure>

## Overview

* **Outcome.** A team whose members share access and budgets.
* **Use this when.** Several users and agents need the same access.
* **Not covered here.** For related tasks, see [Manage users and agents](users-and-agents.md "mention") and [Set budgets](../manage-spend/budgets.md "mention").

## Create a team

1. Click **Teams**.
2. Click **Create team**.
3. In the **Name** field, enter a name.
4. Optional: Enter a description.
5. Optional: Select the access groups that every member gets.
6. Leave **Who gets in** set to **People already added only**.
7. Click **Create team**.

## Add members

1. Click **Teams**.
2. Open the team's menu.
3. Click **Add people**.
4. Select the users and agents to add. To create one, click **Add someone new**.
5. Confirm the selection to add them to the team.

If you add someone who is in another team, they move to this one and lose the access that the other team gave them.

## What members get

Open a team to see its members, access, budgets, and spend this month.

<figure><img src="../.gitbook/assets/team-overview.png" alt="Team overview with requests, tokens, spend, budgets, access groups, and members."><figcaption>The team overview shows its members, access, budgets, and spend.</figcaption></figure>

A team sets the following for its members:

* **Access**. Members use the team's access groups, plus their own.
* **Team budget**. This is one amount that all members share.
* **Budget per member**. This is each member's limit. A budget set on the user or agent replaces it.

AI Hub refuses a request that exceeds any budget that applies to it. To set team budgets, see [Budgets](../manage-spend/budgets.md "mention").

## Remove a member

1. Open the team.
2. Click **Members**.
3. Open the member's menu.
4. Click **Remove from** followed by the team name.
5. Confirm.

They stay in AI Hub without a team. Their keys keep working with the access that they still have.

## Delete a team

You can delete a team only when it has no members. Remove them or move them to another team first.

1. Click **Teams**.
2. Open the team's menu.
3. Click **Delete**.
4. Click **Delete team**.

The team's budgets are deleted with it. You can't undo this.

## Verification

To verify that the team is created, follow these steps:

1. Click **Teams**.
2. Check that the team appears in the list with its number of members.

## If a team can't be deleted

A team can't be deleted for one of the following reasons:

* The team still has members. Remove or move them.
* A [routing strategy](../control-requests/routing-strategies.md "mention") uses the team in its activation. Change the strategy first.

## Next steps

* [Set a budget](../manage-spend/budgets.md "mention")
* [Review usage](../manage-spend/usage.md "mention")
