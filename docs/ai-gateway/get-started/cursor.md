---
hidden: true
description: >-
  Connect Cursor to AI Gateway. Add your AI Gateway API key, address, and model
  to Cursor, and then check your chat and agent requests in Activity.
noIndex: true
---

# Connect Cursor

Connect Cursor to AI Gateway to see what its chat and agent requests send and what they cost. Cursor Tab doesn't go through AI Gateway.

## Overview

Cursor chat and agent requests go through AI Gateway with their own key. Use this page when you want to see what Cursor sends and what it costs. To limit spend, see [Set budgets](../spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* Cursor installed. Recent versions, such as 3.34, show the app name as Grok Build. The setting names on this page are the same.
* A paid Cursor plan. Cursor blocks custom models and your own API key on its free plan, so this setup doesn't work there. Check Cursor's pricing page for the plan that you need.
* A connected model in AI Gateway. If you don't have one yet, complete [Send your first request](quickstart.md).
* A user in AI Gateway with access to that model.

## Create a key for Cursor

Give Cursor its own key, to revoke it without affecting your other apps.

1. Click **Access**.
2. Click **Access keys**.
3. Click **Create key**.
4. In the **Name** field, enter `cursor`.
5. In the **User or agent** field, select the user who runs Cursor.
6. Click **Create key**.
7. In the **Key created** dialog, click **Copy**.

{% hint style="warning" %}
AI Gateway shows a key only once. Copy it before you close the dialog.
{% endhint %}

## Point Cursor at AI Gateway

Add the key, the address, and the model, in that order.

Before you start, copy the address. In AI Gateway, click **Overview**, and then copy the address in the **Models** row of the **Connect to AI Gateway** card.

### Add your key

1. In Cursor, open **Settings**.
2. Click **Models**.
3. In the **OpenAI API Key** field, paste your AI Gateway key.
4. Turn on **Use OpenAI API Key**.

{% hint style="info" %}
* **`401`** **`Unknown API key`.** AI Gateway has no such key. Check that you copied the whole key, or create a new key.
* **`401`** **`This hub only accepts API keys`.** The value in the **OpenAI API Key** field doesn't start with `aih_`, so it isn't an AI Gateway key. Paste your AI Gateway key, not your provider key.
* **`401`** **`Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [Issue API keys](../control/api-keys.md).
* **You can't type in the API key or address fields.** Update Cursor to version 3.15.20 or later.
{% endhint %}

### Set the address

1. Turn on **Override OpenAI Base URL**.
2. Enter `<AI_GATEWAY_URL>` as the base URL.

Replace `<AI_GATEWAY_URL>` with the address that you copied from the **Models** row. Use it as it is, without adding `/v1`.

{% hint style="warning" %}
While **Override OpenAI Base URL** is on, Cursor sends requests for all OpenAI models to AI Gateway, including Cursor's built-in ones. To use the built-in models again, turn off the setting.
{% endhint %}

{% hint style="info" %}
**`404`** **`The AI Hub serves no call on this method and path: check the URL, and the client's base URL`.** Check the address in **Override OpenAI Base URL**. Remove any `/v1` that you added to the end.
{% endhint %}

### Add the model

1. In the **Custom Models** list, add `<MODEL_NAME>`.

Replace `<MODEL_NAME>` with the name of your model, as it appears on the **Connected models** page.

{% hint style="info" %}
* **`403`** **`Your access groups do not include this model`.** Select a model that the user can call. If you selected a built-in OpenAI model, turn off **Override OpenAI Base URL**.
* **Cursor says that the model is already available, or answers without calling AI Gateway.** Your model name is the same as, or starts like, the name of a built-in Cursor model, so Cursor handles it itself. In AI Gateway, change the **Name callers use** for the model to a name that doesn't start with `claude-`, `gpt-`, or `gemini-`, and then add that name to Cursor.
{% endhint %}

## Verification

To verify that Cursor uses AI Gateway, follow these steps:

1. In a Cursor chat, select the model that you added.
2. Send a prompt, such as `Say hello`. Cursor answers. If Cursor shows an error instead, use the notes in [Point Cursor at AI Gateway](cursor.md#point-cursor-at-ai-gateway).
3. In AI Gateway, click **Observability**.
4.  Click **Activity**. Your request appears with your user in the **Who** column and the model in the **Asked for** column.

    <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing three successful requests with the Who, Asked for, Answered by, and Status columns."><figcaption></figcaption></figure>

## Next steps

* [Set a budget for your Cursor key](../spend/budgets.md)
* [Use Codex with AI Gateway](codex.md)
