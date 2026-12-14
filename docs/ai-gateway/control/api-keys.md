---
description: >-
  Create AI Gateway API keys for your people and agents. Limit what each key can
  use, set when it expires, and replace or revoke a lost or leaked key.
noIndex: true
---

# Manage API keys

Apps and agents call AI Gateway with an API key. Each key belongs to a user or agent, and it can use at most what they can. Your provider API key stays in AI Gateway.

<figure><img src="../.gitbook/assets/api-keys.png" alt="API keys page listing each key with its owner, access, budget, spend, and expiry date."><figcaption></figcaption></figure>

## Overview

An API key is what an app or agent sends to call AI Gateway. Use this page when you connect a new app, or when you replace or revoke a key. To manage the owner of a key, see [Manage users and agents](users-and-agents.md). To limit spend, see [Set budgets](../spend/budgets.md). To use a key in an app, see [Connect an app](../get-started/connect-an-app.md).

## Prerequisites

Before you begin, ensure you have the following:

* A user or agent in AI Gateway. They need access to at least one model or tool before their key can call anything.

## Create a key

To create a key, complete the following steps:

1. [Set up the key](api-keys.md#set-up-the-key)
2. [Copy the key](api-keys.md#copy-the-key)

### Set up the key

Complete the following steps:

1. Click **Access**.
2. Click **Access keys**.
3. Click **Create key**.
4. In the **Name** field, enter the app or device that uses the key.
5. In the **User or agent** field, select who the key belongs to.
6. In the **Can use** section, choose one of the following options:
   * **Everything** followed by the owner's name **can use**. The key follows their access as it changes.
   * **Only some of them**, and then select the access groups.
7. Optional: In the **Key budget (optional)** field, click **Set** to [limit what the key spends](../spend/budgets.md).
8. In the **Expires** field, choose when the key expires, or select **On a date you choose**. The default is 90 days, unless an administrator changed it. A key expires at the end of that day, in UTC.

### Copy the key

Complete the following steps:

1. Click **Create key**.
2. In the **Key created** dialog, click **Copy**.
3. Store the key somewhere safe.
4. Click **Done**.

{% hint style="warning" %}
AI Gateway shows a key only once. If you lose it, replace it.
{% endhint %}

## Send the key

Send the key in the `Authorization` header:

```
Authorization: Bearer YOUR_KEY
```

Replace `YOUR_KEY` with your AI Gateway key.

AI Gateway also accepts the key in the `x-api-key` or `X-Gravitee-Api-Key` header.

{% hint style="info" %}
* **`401`** **`Send an API key, or a token from the hub's identity provider`.** The request has no key. Send the key in one of the headers above.
* **`401`** **`This hub only accepts API keys`.** The key doesn't start with `aih_`. Use your AI Gateway key, not your provider key.
* **`401`** **`Unknown API key`.** The key starts with `aih_`, but AI Gateway doesn't know it. It's mistyped or replaced. Use a current key.
* **`401`** **`Your API key has expired`.** Replace the key, or create a new key.
* **`Your access to the AI Hub was deactivated`.** Reactivate the user or agent.
* **`403`** **`Your access groups do not include this model`.** Use a model that the key can call, or change its access.
{% endhint %}

## Change a key

1. Click **Access**.
2. Click **Access keys**.
3. Open the key's **Actions for** menu.
4. Click **Edit…**.
5. Change the name, the owner, the access limit, or the expiry date. To change the owner, click **Change**.
6. Click **Save**.

An expiry date moves only earlier, unless an administrator allows keys to be extended. To give a key a later expiry date, replace it.

{% hint style="warning" %}
If a key is limited to access groups that its owner no longer has, saving the key can remove the limit. The key can then use everything that its owner can. AI Gateway warns you before you save.
{% endhint %}

{% hint style="info" %}
**`403`** **`Your key is limited to access groups you no longer have`.** Edit what the key is limited to.
{% endhint %}

## Replace a key

Replace a key when it's lost or exposed, but you want to keep its name, access, budget, and expiry.

1. Click **Access**.
2. Click **Access keys**.
3. Open the key's **Actions for** menu.
4. Click **Replace key…**.
5. In **The old secret keeps working for**, choose **No time: it leaked**, **1 hour**, **24 hours**, or **7 days**. The default is 24 hours.
6. Choose the expiry date for the new secret.
7. Click **Replace key**.
8. Copy the new key.
9. Update your apps with the new key.

Apps that still use the old key receive a `401` error when it stops working. If the key is expired or has no end, the new secret defaults to 90 days.

## Revoke a key

1. Click **Access**.
2. Click **Access keys**.
3. Open the key's **Actions for** menu.
4. Click **Revoke…**.
5. Click **Revoke key**.

Apps that use the key receive a `401` error from the next call. The key stays listed as revoked. You can't undo this. Deleting a user or agent also revokes their keys. To stop all their keys without deleting anything, deactivate them instead.

## Verification

To verify that the key works, follow these steps:

1. Send a request with the key.
2. Check that the response contains an answer. If it contains an error instead, use the notes in [Send the key](api-keys.md#send-the-key).
3. Click **Observability**.
4. Click **Activity**.
5. Check that the request appears in the list.

## Next steps

Continue with one of the following tasks:

* [Set a budget](../spend/budgets.md)
* [Connect an app](../get-started/connect-an-app.md)
