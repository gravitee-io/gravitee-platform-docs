---
hidden: true
noIndex: true
description: Add the people, bots, and apps that call AI Hub, give them access to models and tools, and deactivate or delete them when they no longer need it.
---

# Manage users and agents

AI Hub has the following two kinds of caller:

* **Person**. A person calls with an API key or a company sign-in.
* **Agent**. An agent is a bot or app that calls with an API key.

<figure><img src="../.gitbook/assets/users-and-agents.png" alt="Users and agents page listing each one with their team, access, spend, and budget."><figcaption>Each row is one person or agent.</figcaption></figure>

Adding a person doesn't send them an invitation or let them sign in to the console. It lets you give them access, keys, and a budget.

## Overview

* **Outcome.** A user or agent that has access to models and tools, keys, and a budget.
* **Use this when.** A person, bot, or app needs to call AI Hub.
* **Not covered here.** For related tasks, see [Manage teams](teams.md "mention"), [Manage API keys](api-keys.md "mention"), and [Set budgets](../manage-spend/budgets.md "mention").

## Add a user or agent

1. Click **Users and agents**.
2. Click **Add user or agent**.
3. Select **Person** or **Agent**.
4. In the **Name** field, enter a name.
5. Optional: Enter an email address.
6. Optional: Select a team.
7. Optional: Choose access groups.

    <figure><img src="../.gitbook/assets/add-agent.png" alt="Add a user or agent panel with Agent selected and a name entered."><figcaption></figcaption></figure>

8. Click **Add and open**. The button also shows the name that you entered.

## Let them make calls

A user or agent can't call anything until they have access and a way to identify themselves.

1. On their **Overview** tab, click **Choose access groups**.
2. Select what they can use.
3. Click **Create key**. See [API keys](api-keys.md "mention").
4. Optional: Click **Set budget**. See [Budgets](../manage-spend/budgets.md "mention").

Their access combines the groups of their team and the groups that you give them directly. To remove a group that you gave directly, open their **Access** tab, and then click **Take away** for that group.

## Deactivate a user or agent

To stop their calls but keep their keys, settings, and history, deactivate them.

1. Open their menu.
2. Click **Deactivate**.
3. Confirm.

To let them call again, open their menu, and then click **Reactivate**. Either change applies within a few seconds.

## Delete a user or agent

You can't delete a user or agent who still holds API keys. [Revoke their keys](api-keys.md#revoke-a-key "mention") first.

1. Open their menu.
2. Click **Delete**.
3. In the confirmation dialog, click **Delete**.

AI Hub refuses their calls immediately, and they no longer appear on the **Usage** page. To keep their history, deactivate them instead.

## Verification

To verify that the user or agent is added, follow these steps:

1. Click **Users and agents**.
2. Check that the user or agent appears in the list.
3. Check that the **Can use** column shows what they can call.

## If something is refused

The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="360">Message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>The email is already used by someone else</td>
            <td>Use a different email address, or open the existing user.</td>
        </tr>
        <tr>
            <td>Delete is blocked because they hold keys</td>
            <td>Revoke their keys, and then delete them.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your access to the AI Hub was deactivated</code></td>
            <td>Reactivate the user or agent.</td>
        </tr>
    </tbody>
</table>

If delete is refused for another reason, check whether a [routing strategy](../control-requests/routing-strategies.md "mention") names them.

## Next steps

* [Create an API key](api-keys.md "mention")
* [Group users into teams](teams.md "mention")
