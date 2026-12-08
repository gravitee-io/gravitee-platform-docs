---
hidden: true
noIndex: true
description: Add the people, bots, and apps that call AI Hub, give them access to models and tools, and deactivate or delete them when they no longer need it.
---

# Users and agents

Everyone and everything that calls AI Hub is a user or an agent:

* **Person**: calls with an API key or a company sign-in.
* **Agent**: a bot or app. It calls with an API key.

<figure><img src="../.gitbook/assets/users-and-agents.png" alt="Users and agents page listing each one with their team, access, spend, and budget"><figcaption></figcaption></figure>

Adding a person doesn't send them an invitation or let them sign in to the console. It lets you give them access, keys, and a budget.

## Add a user or agent

1. Click **Users and agents**, and then click **Add user or agent**.
2. Select **Person** or **Agent**.
3. In the **Name** field, enter a name.
4. Optional: Enter an email address, select a team, and choose access groups.

   <figure><img src="../.gitbook/assets/add-agent.png" alt="Add a user or agent panel with Agent selected and a name entered"><figcaption></figcaption></figure>

5. Click **Add and open**. The button also shows the name that you entered.

## Let them make calls

A user or agent can't call anything until they have access and a way to identify themselves.

1. On their **Overview** tab, click **Choose access groups**, and then select what they can use.
2. Click **Create key**. See [API keys](api-keys.md).
3. Optional: Click **Set budget**. See [Budgets](../manage-spend/budgets.md).

Their access combines the groups of their team and the groups that you give them directly. To remove a group that you gave directly, open their **Access** tab, and then click **Take away** for that group.

## Deactivate a user or agent

Deactivating stops their calls but keeps their keys, settings, and history.

1. Open their menu, and then click **Deactivate**.
2. Confirm.

To let them call again, open their menu, and then click **Reactivate**. Either change applies within a few seconds.

## Delete a user or agent

You can't delete a user or agent who still holds API keys. [Revoke their keys](api-keys.md#revoke-a-key) first.

1. Open their menu, and then click **Delete**.
2. Click **Delete**.

AI Hub refuses their calls immediately, and they no longer appear on the **Usage** page. To keep their history, deactivate them instead.

## Verification

The user or agent appears in the list, and the **Can use** column shows what they can call.

## If something is refused

<table><thead><tr><th width="360">Message</th><th>What to do</th></tr></thead><tbody><tr><td>The email is already used by someone else</td><td>Use a different email address, or open the existing user.</td></tr><tr><td>Delete is blocked because they hold keys</td><td>Revoke their keys, and then delete them.</td></tr><tr><td><code>403</code> <code>Your access to the AI Hub was deactivated</code></td><td>Reactivate the user or agent.</td></tr></tbody></table>

If delete is refused for another reason, check whether a [routing strategy](../control-requests/routing-strategies.md) names them.

## Next steps

* [Create an API key](api-keys.md).
* [Group users into teams](teams.md).
