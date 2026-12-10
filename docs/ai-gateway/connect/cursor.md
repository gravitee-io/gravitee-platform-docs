---
hidden: true
noIndex: true
description: Connect Cursor to AI Gateway. Add your AI Gateway API key, address, and model to Cursor, and then check your chat and agent requests in Activity.
---

# Connect Cursor

Connect Cursor to AI Gateway to see what its chat and agent requests send and what they cost. Cursor Tab doesn't go through AI Gateway.

## Overview

* **Outcome.** Cursor chat and agent requests go through AI Gateway with their own key.
* **Use this when.** You want to see what Cursor sends and what it costs.
* **Not covered here.** For related tasks, see [Connect an app](connect-an-app.md) and [Set budgets](../manage-spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* Cursor installed, on a plan that lets you use your own API key.
* A connected model in AI Gateway. If you don't have one yet, complete the [Send your first request](../get-started/quickstart.md).
* A user in AI Gateway with access to that model.

## Create a key for Cursor

Give Cursor its own key, so that you can revoke it without affecting your other apps.

1. In AI Gateway, click **Connect an app**.

    <figure><img src="../.gitbook/assets/connect-an-app.png" alt="Connect an app page with the model, sign-in method, and user fields and a sample request."><figcaption></figcaption></figure>

2. In the **For** field, select the user who runs Cursor.
3. Click **Create one for** followed by their name.

4. In the **Name** field, enter `cursor`.
5. Click **Create key**.
6. Copy the key. AI Gateway shows it only once.

## Point Cursor at AI Gateway

Add the key, the address, and the model, in that order.

### Add your key

1. In Cursor, open **Settings**.
2. Click **Models**.
3. In the **OpenAI API Key** field, paste your AI Gateway key.

{% hint style="info" %}
* **`401` `This hub only accepts API keys` or `Unknown API key`.** AI Gateway doesn't accept the key. In the **OpenAI API Key** field, use your AI Gateway key, not your provider key. AI Gateway keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`401` `Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [API keys](../control-access/api-keys.md).
* **You can't type in the API key or address fields.** Update Cursor to version 3.15.20 or later.
{% endhint %}

### Set the address

1. Turn on **Override OpenAI Base URL**.
2. Enter `<AI_HUB_BASE_URL>` as the base URL.

Replace `<AI_HUB_BASE_URL>` with the address under **Endpoint** on the **Connect an app** page in AI Gateway. Use it as it is, without adding `/v1`.

{% hint style="warning" %}
While **Override OpenAI Base URL** is on, Cursor sends requests for all OpenAI models to AI Gateway, including Cursor's built-in ones. To use the built-in models again, turn off the setting.
{% endhint %}

{% hint style="info" %}
**`404` `The AI Gateway serves no call on this method and path`.** Check the address in **Override OpenAI Base URL**. Remove any `/v1` that you added to the end.
{% endhint %}

### Add the model

1. Under **Custom Models**, add `<MODEL_NAME>`.

Replace `<MODEL_NAME>` with the name of your model, as it appears in AI Gateway.

{% hint style="info" %}
* **`403` `Your access groups do not include this model`.** Select a model that the user can call. If you selected a built-in OpenAI model, turn off **Override OpenAI Base URL**.
* **Cursor says that the model is already available.** Your model has the same name as a built-in Cursor model. In AI Gateway, offer the model under a different public name, and then add that name to Cursor.
{% endhint %}

## Verification

To verify that Cursor uses AI Gateway, follow these steps:

1. In a Cursor chat, select the model that you added.
2. Send a prompt, such as `Say hello`. Cursor answers. If Cursor shows an error instead, use the notes in [Point Cursor at AI Gateway](#point-cursor-at-ai-gateway).
3. In AI Gateway, click **Activity**. Your request appears with the user, the model, and the status `200`.

    <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing successful requests with the user, the requested model, and the status."><figcaption></figcaption></figure>

## Next steps

* [Set a budget for your Cursor key](../manage-spend/budgets.md)
* [Use Codex with AI Gateway](codex.md)
