---
hidden: true
noIndex: true
description: Create AI Gateway API keys for your people and agents. Limit what each key can use, set when it expires, and replace or revoke a lost or leaked key.
---

# Manage API keys

Apps and agents call AI Gateway with an API key. Each key belongs to a user or agent, and it can use at most what they can. Your provider API key stays in AI Gateway.

<figure><img src="../.gitbook/assets/api-keys.png" alt="API keys page listing each key with its owner, access, budget, spend, and expiry date."><figcaption></figcaption></figure>

## Overview

* **Outcome.** An API key that an app or agent uses to call AI Gateway.
* **Use this when.** You connect a new app, or you replace or revoke a key.
* **Not covered here.** For related tasks, see [Manage users and agents](users-and-agents.md), [Set budgets](../manage-spend/budgets.md), and [Connect an app](../connect/connect-an-app.md).

## Prerequisites

Before you begin, ensure you have the following:

* A user or agent in AI Gateway. They need access to at least one model or tool before their key can call anything.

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
6. Optional: Next to **Key budget**, click **Set** to [limit what the key spends](../manage-spend/budgets.md).
7. In the **Expires** field, choose when the key expires. The default is 90 days. A key expires at the end of that day, in UTC.

### Copy the key

Complete the following steps:

1. Click **Create key**.
2. Click **Copy**.
3. Store the key somewhere safe.
4. Click **Done**.

{% hint style="warning" %}
AI Gateway shows a key only once. If you lose it, replace it.
{% endhint %}

## Send the key

Send the key in the `Authorization` header:

```text
Authorization: Bearer <AI_HUB_API_KEY>
```

Replace the following placeholder:

* `<AI_HUB_API_KEY>`. This is your AI Gateway key.

AI Gateway also accepts the key in the `x-api-key` or `X-Gravitee-Api-Key` header.

{% hint style="info" %}
* **`401` `This hub only accepts API keys` or `Unknown API key`.** AI Gateway doesn't accept the key. Use your AI Gateway key, not your provider key. AI Gateway keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`401` `Your API key has expired`.** Edit the key's expiry date, or create a new key.
* **`403` `Your access to the AI Gateway was deactivated`.** Reactivate the user or agent.
* **`403` `Your access groups do not include this model`.** Use a model that the key can call, or change its access.
{% endhint %}

## Change a key

1. Open the key's menu.
2. Click **Edit**.
3. Change the name, the owner, the access limit, or the expiry date.
4. Click **Save**.

{% hint style="warning" %}
If a key is limited to access groups that its owner no longer has, saving the key can remove the limit. The key can then use everything that its owner can. AI Gateway warns you before you save.
{% endhint %}

{% hint style="info" %}
**`403` `Your key is limited to access groups you no longer have`.** Edit what the key is limited to.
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
2. Check that the response contains an answer. If it contains an error instead, use the notes in [Send the key](#send-the-key).
3. Click **Activity**.
4. Check that the request appears in the list.

## Next steps

* [Set a budget](../manage-spend/budgets.md)
* [Connect an app](../connect/connect-an-app.md)
