---
description: >-
  Add the people, bots, and apps that call AI Gateway, give them access to
  models and tools, and deactivate or delete them when they no longer need it.
noIndex: true
---

# Manage users and agents

AI Gateway has the following two kinds of caller:

* **Person**. A person calls with an API key or a company sign-in.
* **Agent**. An agent is a bot or app that calls with an API key.

<figure><img src="../.gitbook/assets/users-and-agents.png" alt="Users and agents page listing each one with their team, access, spend, and budget."><figcaption><p>Each row is one person or agent.</p></figcaption></figure>

Adding a person doesn't send them an invitation or let them sign in to the console. It lets you give them access, keys, and a budget.

## Overview

Everyone and everything that calls AI Gateway is a user or an agent. Use this page when a person, bot, or app needs to call AI Gateway. Once you add one, you give them access to models and tools, keys, and a budget. To group callers, see [Manage teams](teams.md). To issue keys, see [Manage API keys](api-keys.md). To limit spend, see [Set budgets](../spend/budgets.md).

## Add a user or agent

1. Click **Access**.
2. Click **Users and agents**.
3. Click **Add user or agent**.
4. Select **Person** or **Agent**.
5. In the **Name** field, enter a name.
6. Optional: In the **Email (optional)** field, enter an email address.
7. Optional: In the **Team (optional)** field, select a team.
8.  Optional: In the **Give access to (optional)** field, choose access groups. When the team already gives groups, the field reads **Also give access to (optional)**.

    <figure><img src="../.gitbook/assets/add-agent.png" alt="Add a user or agent panel with Agent selected and a name entered."><figcaption></figcaption></figure>
9. Click **Add and open**. The button also shows the name that you entered.

{% hint style="info" %}
**`<NAME> already has the email <EMAIL>`.** Use a different email address, or open the existing user.
{% endhint %}

## Let them make calls

A user or agent can't call anything until they have access and a way to identify themselves. The **Overview** tab of a new user or agent lists the steps.

1. Click **Choose access groups**.
2. Select what they can use.
3. Click **Create key**. See [API keys](api-keys.md).
4. Optional: Click **Set budget**. See [Budgets](../spend/budgets.md).

Their access combines the groups of their team and the groups that you give them directly. To remove a group that you gave directly, complete the following steps:

1. Open their **Access** tab.
2. Open the group's menu.
3. Click **Take away from** followed by their name.
4. Click **Take away**.

## Deactivate a user or agent

To stop their calls but keep their keys, settings, and history, deactivate them.

1. Click **Access**.
2. Click **Users and agents**.
3. Open the **Actions for** menu of the user or agent.
4. Click **Deactivate…**.
5. Click **Deactivate**, followed by their name.

To let them call again, open the same menu, and then click **Reactivate**. AI Gateway applies either change from the gateway's next sync.

{% hint style="info" %}
**`Your access to the AI Hub was deactivated`.** Reactivate the user or agent.
{% endhint %}

## Delete a user or agent

Deleting a user or agent revokes their API keys. The keys stay listed as revoked. To keep their history, deactivate them instead.

1. Click **Access**.
2. Click **Users and agents**.
3. Open the **Actions for** menu of the user or agent.
4. Click **Delete…**.
5. In the confirmation dialog, click **Delete**.

AI Gateway refuses their calls immediately, and they no longer appear on the **Usage** page. To stop their calls but keep their history, click **Deactivate instead** in the dialog.

{% hint style="info" %}
* **A rule may still admit them.** If an identity provider rule admits the person, deleting doesn't stop their calls, because the rule adds them back on their next call. Deactivate them instead.
* **Your role can't revoke their keys.** Ask an administrator to delete them.
* **The delete is refused.** Check whether a [routing strategy](../routing/routing-strategies.md) names them.
{% endhint %}

## Verification

To verify that the user or agent is added, follow these steps:

1. Click **Access**.
2. Click **Users and agents**.
3. Check that the user or agent appears in the list.
4. Check that the **Can use** column shows what they can call.

## Next steps

Continue with one of the following tasks:

* [Create an API key](api-keys.md)
* [Group users into teams](teams.md)
