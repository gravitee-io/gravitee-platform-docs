---
hidden: true
noIndex: true
description: Group people and agents into AI Hub teams to give them the same access to models and tools, share one budget, and set a spending limit per member.
---

# Teams

A team gives several users and agents the same access at once. You can also set one budget that the team shares, and a budget for each member. A user or agent can be in only one team.

<figure><img src="../.gitbook/assets/teams.png" alt="Teams page listing a team with its members, access groups, and budgets"><figcaption></figcaption></figure>

## Create a team

1. Click **Teams**, and then click **Create team**.
2. In the **Name** field, enter a name.
3. Optional: Enter a description, and select the access groups that every member gets.
4. Leave **Who gets in** set to **People already added only**.
5. Click **Create team**.

## Add members

1. Click **Teams**.
2. Open the team's menu, and then click **Add people**.
3. Select the users and agents to add. To create one, click **Add someone new**.
4. Click the button at the bottom to add them to the team.

If you add someone who is in another team, they move to this one and lose the access that the other team gave them.

## What members get

Open a team to see its members, access, budgets, and spend this month.

<figure><img src="../.gitbook/assets/team-overview.png" alt="Team overview with requests, tokens, spend, budgets, access groups, and members"><figcaption></figcaption></figure>

* **Access**: members can use the team's access groups, plus their own.
* **Team budget**: one amount that all members share.
* **Budget per member**: each member's limit. A budget set on the user or agent replaces it.

A request must fit within every budget that applies to it. To set team budgets, see [Budgets](../manage-spend/budgets.md).

## Remove a member

1. Open the team, and then click **Members**.
2. Open the member's menu, and then click **Remove from** followed by the team name.
3. Confirm.

They stay in AI Hub without a team. Their keys keep working with the access that they still have.

## Delete a team

You can delete a team only when it has no members. Remove them or move them to another team first.

1. Click **Teams**.
2. Open the team's menu, and then click **Delete**.
3. Click **Delete team**.

The team's budgets are deleted with it. You can't undo this.

## Verification

The team appears in the list with its number of members.

## If a team can't be deleted

* The team still has members. Remove or move them.
* A [routing strategy](../control-requests/routing-strategies.md) uses the team in its activation. Change the strategy first.

## Next steps

* [Set a budget](../manage-spend/budgets.md).
* [Review usage](../manage-spend/usage.md).
