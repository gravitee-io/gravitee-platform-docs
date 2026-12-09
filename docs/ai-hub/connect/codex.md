---
hidden: true
noIndex: true
description: Connect Codex CLI to AI Hub. Add AI Hub as a model provider in your Codex configuration, and then check your requests in Activity.
---

# Connect Codex

Route Codex CLI through AI Hub to see what it sends and what it costs, without giving it your provider API key.

## Overview

* **Outcome.** Codex CLI sends its requests through AI Hub with its own key.
* **Use this when.** You want to see what Codex sends and what it costs.
* **Not covered here.** For related tasks, see [Connect an app](connect-an-app.md "mention") and [Set budgets](../manage-spend/budgets.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* [Codex CLI](https://developers.openai.com/codex) installed.
* An OpenAI model [connected in AI Hub](../add-models/connected-models.md "mention").
* A user in AI Hub with access to that model.

## Create a key for Codex

Give Codex its own key, so that you can revoke it without affecting your other apps. [Create an API key](../control-access/api-keys.md#create-a-key "mention") named `codex`, and then copy it.

## Point Codex at AI Hub

1. Open `~/.codex/config.toml`. If the file doesn't exist, create it.
2. Add the following settings. Put the first two lines before any section header in square brackets. If the file already sets `model` or `model_provider`, change those lines instead.

   ```toml
   model = "<MODEL_NAME>"
   model_provider = "aihub"

   [model_providers.aihub]
   name = "AI Hub"
   base_url = "<AI_HUB_BASE_URL>"
   env_key = "AI_HUB_API_KEY"
   wire_api = "responses"
   ```

   Replace the following placeholders:

   * `<MODEL_NAME>`. This is the name of your model, as it appears in AI Hub.
   * `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page in AI Hub. Use it as it is, without adding `/v1`.

3. Set your AI Hub key in the terminal where you run Codex:

   ```bash
   export AI_HUB_API_KEY="<AI_HUB_API_KEY>"
   ```

   Replace the following placeholder:

   * `<AI_HUB_API_KEY>`. This is the key that you created for Codex.

4. Start Codex:

   ```bash
   codex
   ```

Codex might warn that it didn't find metadata for your model. Your requests still go through AI Hub.

## Verification

To verify that Codex uses AI Hub, follow these steps:

1. In Codex, send a prompt, such as `Say hello`. Codex answers.
2. In AI Hub, click **Activity**. Your request appears with the user, the model, and the status `200`.

## If Codex shows an error

Codex retries a failed request a few times before it shows the error. The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="320">Message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>Missing environment variable: `AI_HUB_API_KEY`</code></td>
            <td>Set the variable in the same terminal, and then start Codex again.</td>
        </tr>
        <tr>
            <td><code>401 Unauthorized: Unknown API key</code></td>
            <td>Use your AI Hub key, not your provider key.</td>
        </tr>
        <tr>
            <td><code>403 Forbidden: Your access groups do not include this model</code></td>
            <td>Check that <code>model</code> matches a name in AI Hub that the user can call.</td>
        </tr>
        <tr>
            <td><code>404 Not Found: The AI Hub serves no call on this method and path</code></td>
            <td>Check <code>base_url</code>. Remove any <code>/v1</code> that you added to the end.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Set a budget for your Codex key](../manage-spend/budgets.md "mention")
