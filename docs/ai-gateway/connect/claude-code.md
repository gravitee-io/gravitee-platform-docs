---
hidden: true
noIndex: true
description: Route Claude Code through AI Gateway. Add your AI Gateway address, API key, and model names to Claude Code, and then check the requests in Activity.
---

# Connect Claude Code

Route Claude Code through AI Gateway to see what it sends and what it costs, without giving it your Anthropic API key.

This guide uses Claude models. Anthropic doesn't support using Claude Code with other models through a gateway.

## Overview

* **Outcome.** Claude Code sends its requests through AI Gateway with its own key.
* **Use this when.** You want to see what Claude Code sends and what it costs.
* **Not covered here.** For related tasks, see [Connect an app](connect-an-app.md) and [Set budgets](../manage-spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* [Claude Code](https://code.claude.com/docs/en/setup) installed.
* An Anthropic connection in AI Gateway that offers at least one Sonnet or Opus model and one Haiku model. Claude Code uses the Haiku model for background tasks.
* A user in AI Gateway with access to those models.

## Create a key for Claude Code

Give Claude Code its own key, so that you can revoke it without affecting your other apps.

1. Click **Connect an app**.
2. In the **For** field, select the user who runs Claude Code.
3. Click **Create one for** followed by their name.
4. In the **Name** field, enter `claude-code`.
5. Click **Create key**.
6. Copy the key. AI Gateway shows it only once.

## Point Claude Code at AI Gateway

1. Open `~/.claude/settings.json`. If the file doesn't exist, create it.
2. Add the following values to the `env` object. Keep any settings that the file already has.

   ```json
   {
     "env": {
       "ANTHROPIC_BASE_URL": "<AI_HUB_BASE_URL>",
       "ANTHROPIC_AUTH_TOKEN": "<AI_HUB_API_KEY>",
       "ANTHROPIC_MODEL": "<MODEL_NAME>",
       "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<HAIKU_MODEL_NAME>"
     }
   }
   ```

   Replace the following placeholders:

   * `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page. Use it as it is, without adding `/v1`.
   * `<AI_HUB_API_KEY>`. This is the key that you created for Claude Code.
   * `<MODEL_NAME>`. This is the name of your Sonnet or Opus model, as it appears in AI Gateway. For example, `claude-sonnet-5`.
   * `<HAIKU_MODEL_NAME>`. This is the name of your Haiku model. For example, `claude-haiku-4-5`.

3. Save the file.
4. Restart Claude Code.

{% hint style="warning" %}
Don't put your key in a project's `.claude/settings.json` file. That file is shared with everyone who clones the project.
{% endhint %}

{% hint style="info" %}
**Key.**

* **`API Error: 401 This hub only accepts API keys` or `Unknown API key`.** AI Gateway doesn't accept the key. In `ANTHROPIC_AUTH_TOKEN`, use your AI Gateway key, not your Anthropic key. AI Gateway keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`API Error: 401 Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [API keys](../control-access/api-keys.md).
{% endhint %}

{% hint style="info" %}
**Address.**

* **`404` `The AI Gateway serves no call on this method and path` or `There's an issue with the selected model`.** Check `ANTHROPIC_BASE_URL`. Remove any `/v1` that you added to the end.
{% endhint %}

Set both model names. If you don't, Claude Code asks for its default model, and AI Gateway refuses the request unless you offer that exact model.

{% hint style="info" %}
**Model names.**

* **`API Error: 403 Your access groups do not include this model`.** Check that both model names are set and match names in AI Gateway. If you switched models with `/model`, switch to a model that the user can call.
{% endhint %}

## Verification

To verify that Claude Code uses AI Gateway, follow these steps:

1. In Claude Code, enter `/status`. The **Status** tab shows your AI Gateway address next to **Anthropic base URL**.
2. Send a prompt, such as `Say hello`. Claude Code answers. If Claude Code shows an error instead, use the notes in [Point Claude Code at AI Gateway](#point-claude-code-at-ai-gateway).
3. In AI Gateway, click **Activity**. Your request appears with the user, the model, and the status `200`.

    <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing successful requests with the user, the requested model, and the status."><figcaption></figcaption></figure>

A request with a wrong key doesn't appear on the **Activity** page.

## Next steps

* [Set a budget for your Claude Code key](../manage-spend/budgets.md)
* [Use Cursor with AI Gateway](cursor.md)
* [Use Codex with AI Gateway](codex.md)
