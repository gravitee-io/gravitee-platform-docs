---
hidden: true
noIndex: true
description: Create AI Hub API keys for your people and agents. Limit what each key can use, set when it expires, and replace or revoke a lost or leaked key.
---

# Manage API keys

Apps and agents call AI Hub with an API key. Each key belongs to a user or agent, and it can use at most what they can. Your provider API key stays in AI Hub.

<figure><img src="../.gitbook/assets/api-keys.png" alt="API keys page listing each key with its owner, access, budget, spend, and expiry date."><figcaption></figcaption></figure>

## Overview

* **Outcome.** An API key that an app or agent uses to call AI Hub.
* **Use this when.** You connect a new app, or you replace or revoke a key.
* **Not covered here.** For related tasks, see [Manage users and agents](users-and-agents.md "mention"), [Set budgets](../manage-spend/budgets.md "mention"), and [Connect an app](../connect/connect-an-app.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* A user or agent in AI Hub. They need access to at least one model or tool before their key can call anything.

## Create a key

To create a key, complete the following steps:

1. [Set up the key](#set-up-the-key)
2. [Copy the key](#copy-the-key)

### Set up the key

Complete the following steps:

1. Click **API keys**.
2. Click **Create key**.
3. In the **Name** field, enter the app or device that uses the key.
4. In the **User or agent** field, select who the key belongs to.
5. Under **Can use**, choose one of the following options:
   * Everything the user or agent can use. The key follows their access as it changes.
   * **Only some of them**, and then select the access groups.
6. Optional: Next to **Key budget**, click **Set** to [limit what the key spends](../manage-spend/budgets.md "mention").
7. In the **Expires** field, choose when the key expires. The default is 90 days. A key expires at the end of that day, in UTC.

### Copy the key

Complete the following steps:

1. Click **Create key**.
2. Click **Copy**.
3. Store the key somewhere safe.
4. Click **Done**.

{% hint style="warning" %}
AI Hub shows a key only once. If you lose it, replace it.
{% endhint %}

## Send the key

Send the key in the `Authorization` header:

```text
Authorization: Bearer <AI_HUB_API_KEY>
```

Replace the following placeholder:

* `<AI_HUB_API_KEY>`. This is your AI Hub key.

AI Hub also accepts the key in the `x-api-key` or `X-Gravitee-Api-Key` header.

## Change a key

1. Open the key's menu.
2. Click **Edit**.
3. Change the name, the owner, the access limit, or the expiry date.
4. Click **Save**.

{% hint style="warning" %}
If a key is limited to access groups that its owner no longer has, saving the key can remove the limit. The key can then use everything that its owner can. AI Hub warns you before you save.
{% endhint %}

## Replace a key

Replace a key when it's lost or exposed, but you want to keep its name, access, budget, and expiry.

1. Open the key's menu.
2. Click **Replace key**.
3. Confirm.
4. Copy the new key.
5. Update your apps with the new key. The old key stops working within a few seconds.

Replacing an expired key doesn't extend it. To extend it, edit the expiry date.

## Revoke a key

1. Open the key's menu.
2. Click **Revoke**.
3. Click **Revoke key**.

You can't undo this. You also need to revoke a user's or agent's keys before you can delete them. To stop all their keys without deleting anything, deactivate them instead.

## Verification

To verify that the key works, follow these steps:

1. Send a request with the key.
2. Check that the response contains an answer.
3. Click **Activity**.
4. Check that the request appears in the list.

## If a request is refused

The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="360">Status and message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>401</code> <code>Unknown API key</code></td>
            <td>The key is mistyped, replaced, or revoked. Use a current key.</td>
        </tr>
        <tr>
            <td><code>401</code> <code>Your API key has expired</code></td>
            <td>Edit the key's expiry date, or create a new key.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your access to the AI Hub was deactivated</code></td>
            <td>Reactivate the user or agent.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your access groups do not include this model</code></td>
            <td>Use a model that the key can call, or change its access.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your key is limited to access groups you no longer have</code></td>
            <td>Edit what the key is limited to.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Set a budget](../manage-spend/budgets.md "mention")
* [Connect an app](../connect/connect-an-app.md "mention")
