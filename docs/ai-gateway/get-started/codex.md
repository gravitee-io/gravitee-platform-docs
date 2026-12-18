---
hidden: true
description: >-
  Connect Codex CLI to AI Gateway. Add AI Gateway as a model provider in your
  Codex configuration, and then check your requests in Activity.
noIndex: true
---

# Connect Codex

Route Codex CLI through AI Gateway to see what it sends and what it costs, without giving it your provider API key.

## Overview

Codex CLI sends its requests through AI Gateway with its own key, without your provider API key. Use this page when you want to see what Codex sends and what it costs. To limit spend, see [Set budgets](../spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* [Codex CLI](https://developers.openai.com/codex) installed.
* An OpenAI or Anthropic model [connected in AI Gateway](../connect/connected-models.md).
* A user in AI Gateway with access to that model.

## Create a key for Codex

Give Codex its own key, to revoke it without affecting your other apps.

1. Click **Access**.
2. Click **Access keys**.
3. Click **Create key**.
4. In the **Name** field, enter `codex`.
5. In the **User or agent** field, select the user who runs Codex.
6. Click **Create key**.
7. In the **Key created** dialog, click **Copy**.

{% hint style="warning" %}
AI Gateway shows a key only once. Copy it before you close the dialog.
{% endhint %}

## Point Codex at AI Gateway

Add AI Gateway as a model provider, and then give Codex your key.

### Add AI Gateway as a provider

1. In AI Gateway, click **Overview**.
2. In the **Connect to AI Gateway** card, copy the address in the **Models** row.
3. Open `~/.codex/config.toml`. If the file doesn't exist, create it.
4.  Add the following settings. Put the first two lines before any section header in square brackets. If the file already sets `model` or `model_provider`, change those lines instead.

    ```toml
    model = "<MODEL_NAME>"
    model_provider = "aihub"

    [model_providers.aihub]
    name = "AI Gateway"
    base_url = "<AI_GATEWAY_URL>"
    env_key = "AI_GATEWAY_API_KEY"
    wire_api = "responses"
    ```

    Replace the following placeholders:

    * `<MODEL_NAME>`. This is the name of your model, as it appears on the **Connected models** page.
    * `<AI_GATEWAY_URL>`. This is the address that you copied from the **Models** row. Use it as it is, without adding `/v1`.

### Set your key and start Codex

1.  Set your AI Gateway key in the terminal where you run Codex:

    ```bash
    export AI_GATEWAY_API_KEY="YOUR_KEY"
    ```

    Replace the following placeholder:

    * `YOUR_KEY`. This is the key that you created for Codex.
2.  Start Codex:

    ```bash
    codex
    ```

If Codex shows an error, check the following:

{% hint style="info" %}
* **`` Missing environment variable: `AI_GATEWAY_API_KEY` `` .** Set the variable in the same terminal, and then start Codex again.
* **`401 Unauthorized: Unknown API key`.** AI Gateway has no such key. Check that you copied the whole key, or create a new key.
* **`401 Unauthorized: This hub only accepts API keys`.** The value in `AI_GATEWAY_API_KEY` doesn't start with `aih_`, so it isn't an AI Gateway key. Use the key that you created for Codex.
* **`401 Unauthorized: Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [Issue API keys](../control/api-keys.md).
* **`403 Forbidden: Your access groups do not include this model`.** Check that `model` matches a name that the user can call.
* **`404 Not Found: The AI Hub serves no call on this method and path: check the URL, and the client's base URL`.** Check `base_url`. Remove any `/v1` that you added to the end.
{% endhint %}

If you use a model that isn't an OpenAI model, Codex prints `Model metadata for <MODEL_NAME> not found. Defaulting to fallback metadata`. Codex still sends the request, so you can ignore the message.

## Verification

To verify that Codex uses AI Gateway, follow these steps:

1. In Codex, send a prompt, such as `Say hello`.
2. Check that Codex answers. If it shows an error, use the notes in [Set your key and start Codex](codex.md#set-your-key-and-start-codex).
3. In AI Gateway, click **Observability**.
4. Click **Activity**. Your request appears with your user in the **Who** column and the model in the **Asked for** column.

## Next steps

* [Set a budget for your Codex key](../spend/budgets.md)
