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
* **Not covered here.** For related tasks, see [Connect an app](connect-an-app.md) and [Set budgets](../manage-spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* [Codex CLI](https://developers.openai.com/codex) installed.
* An OpenAI model [connected in AI Hub](../add-models/connected-models.md).
* A user in AI Hub with access to that model.

## Create a key for Codex

Give Codex its own key, so that you can revoke it without affecting your other apps. [Create an API key](../control-access/api-keys.md#create-a-key) named `codex`, and then copy it.

## Point Codex at AI Hub

Add AI Hub as a model provider, and then give Codex your key.

### Add AI Hub as a provider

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

{% hint style="info" %}
* **`403 Forbidden: Your access groups do not include this model`.** Check that `model` matches a name in AI Hub that the user can call.
* **`404 Not Found: The AI Hub serves no call on this method and path`.** Check `base_url`. Remove any `/v1` that you added to the end.
{% endhint %}

### Set your key and start Codex

1. Set your AI Hub key in the terminal where you run Codex:

   ```bash
   export AI_HUB_API_KEY="<AI_HUB_API_KEY>"
   ```

   Replace the following placeholder:

   * `<AI_HUB_API_KEY>`. This is the key that you created for Codex.

2. Start Codex:

   ```bash
   codex
   ```

Codex might warn that it didn't find metadata for your model. Your requests still go through AI Hub.

{% hint style="info" %}
* **``Missing environment variable: `AI_HUB_API_KEY` ``.** Set the variable in the same terminal, and then start Codex again.
* **`401 Unauthorized: This hub only accepts API keys` or `Unknown API key`.** AI Hub doesn't accept the key. Use your AI Hub key, not your provider key. AI Hub keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`401 Unauthorized: Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [API keys](../control-access/api-keys.md).
{% endhint %}

## Verification

To verify that Codex uses AI Hub, follow these steps:

1. In Codex, send a prompt, such as `Say hello`. Codex answers. Codex retries a failed request a few times before it shows an error. If it shows an error, use the notes in [Point Codex at AI Hub](#point-codex-at-ai-hub).
2. In AI Hub, click **Activity**. Your request appears with the user, the model, and the status `200`.

## Next steps

* [Set a budget for your Codex key](../manage-spend/budgets.md)
