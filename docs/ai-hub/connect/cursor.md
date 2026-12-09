---
hidden: true
noIndex: true
description: Connect Cursor to AI Hub. Add your AI Hub API key, address, and model to Cursor, and then check your chat and agent requests in Activity.
---

# Connect Cursor

Connect Cursor to AI Hub to see what its chat and agent requests send and what they cost. Cursor Tab doesn't go through AI Hub.

## Overview

* **Outcome.** Cursor chat and agent requests go through AI Hub with their own key.
* **Use this when.** You want to see what Cursor sends and what it costs.
* **Not covered here.** For related tasks, see [Connect an app](connect-an-app.md "mention") and [Set budgets](../manage-spend/budgets.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* Cursor installed, on a plan that lets you use your own API key.
* A connected model in AI Hub. If you don't have one yet, complete the [Send your first request](../get-started/quickstart.md "mention").
* A user in AI Hub with access to that model.

## Create a key for Cursor

Give Cursor its own key, so that you can revoke it without affecting your other apps.

1. In AI Hub, click **Connect an app**.

    <figure><img src="../.gitbook/assets/connect-an-app.png" alt="Connect an app page with the model, sign-in method, and user fields and a sample request."><figcaption></figcaption></figure>

2. In the **For** field, select the user who runs Cursor.
3. Click **Create one for** followed by their name.

4. In the **Name** field, enter `cursor`.
5. Click **Create key**.
6. Copy the key. AI Hub shows it only once.

## Point Cursor at AI Hub

1. In Cursor, open **Settings**.
2. Click **Models**.
3. In the **OpenAI API Key** field, paste your AI Hub key.
4. Turn on **Override OpenAI Base URL**.
5. Enter `<AI_HUB_BASE_URL>` as the base URL.
6. Under **Custom Models**, add `<MODEL_NAME>`.

Replace the following placeholders:

* `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page in AI Hub. Use it as it is, without adding `/v1`.
* `<MODEL_NAME>`. This is the name of your model, as it appears in AI Hub.

{% hint style="warning" %}
While **Override OpenAI Base URL** is on, Cursor sends requests for all OpenAI models to AI Hub, including Cursor's built-in ones. To use the built-in models again, turn off the setting.
{% endhint %}

## Verification

To verify that Cursor uses AI Hub, follow these steps:

1. In a Cursor chat, select the model that you added.
2. Send a prompt, such as `Say hello`. Cursor answers.
3. In AI Hub, click **Activity**. Your request appears with the user, the model, and the status `200`.

    <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing successful requests with the user, the requested model, and the status."><figcaption></figcaption></figure>

## If the request fails

The following table lists each problem and what to do about it:

<table>
    <thead>
        <tr>
            <th width="320">Problem</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>401</code> <code>Unknown API key</code></td>
            <td>Check the <strong>OpenAI API Key</strong> field. Use your AI Hub key, not your provider key.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your access groups do not include this model</code></td>
            <td>Select a model that the user can call. If you selected a built-in OpenAI model, turn off <strong>Override OpenAI Base URL</strong>.</td>
        </tr>
        <tr>
            <td><code>404</code> <code>The AI Hub serves no call on this method and path</code></td>
            <td>Check the address in <strong>Override OpenAI Base URL</strong>. Remove any <code>/v1</code> that you added to the end.</td>
        </tr>
        <tr>
            <td>Cursor says that the model is already available</td>
            <td>Your model has the same name as a built-in Cursor model. In AI Hub, offer the model under a different public name, and then add that name to Cursor.</td>
        </tr>
        <tr>
            <td>You can't type in the API key or address fields</td>
            <td>Update Cursor to version 3.15.20 or later.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Set a budget for your Cursor key](../manage-spend/budgets.md "mention")
* [Use Codex with AI Hub](codex.md "mention")
