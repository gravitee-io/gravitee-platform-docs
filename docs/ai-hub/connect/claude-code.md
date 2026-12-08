---
hidden: true
noIndex: true
description: Route Claude Code through AI Hub. Add your AI Hub address, API key, and model names to Claude Code, and then check the requests in Activity.
---

# Claude Code

Route Claude Code through AI Hub to see what it sends and what it costs, without giving it your Anthropic API key.

This guide uses Claude models. Anthropic doesn't support using Claude Code with other models through a gateway.

## Prerequisites

* [Claude Code](https://code.claude.com/docs/en/setup) installed.
* An Anthropic connection in AI Hub that offers at least one Sonnet or Opus model and one Haiku model. Claude Code uses the Haiku model for background tasks.
* A user in AI Hub who can call those models.

## Create a key for Claude Code

Give Claude Code its own key, so that you can revoke it without affecting your other apps.

1. Click **Connect an app**.
2. In the **For** field, select the user who runs Claude Code.
3. Click **Create one for** followed by their name.
4. In the **Name** field, enter `claude-code`.
5. Click **Create key**.
6. Copy the key. AI Hub shows it only once.

## Point Claude Code at AI Hub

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

   * `<AI_HUB_BASE_URL>`: the address under **Endpoint** on the **Connect an app** page. Use it as it is, without adding `/v1`.
   * `<AI_HUB_API_KEY>`: the key that you created for Claude Code.
   * `<MODEL_NAME>`: the name of your Sonnet or Opus model, as it appears in AI Hub. For example, `claude-sonnet-5`.
   * `<HAIKU_MODEL_NAME>`: the name of your Haiku model. For example, `claude-haiku-4-5`.

3. Save the file, and then restart Claude Code.

{% hint style="warning" %}
Don't put your key in a project's `.claude/settings.json` file. That file is shared with everyone who clones the project.
{% endhint %}

Set both model names. If you don't, Claude Code asks for its default model, and AI Hub refuses the request unless you offer that exact model.

## Verification

1. In Claude Code, enter `/status`. The **Status** tab shows your AI Hub address next to **Anthropic base URL**.
2. Send a prompt, such as `Say hello`. Claude Code answers.
3. In AI Hub, click **Activity**. Your request appears with the user, the model, and the status `200`.

   <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing successful requests with the user, the requested model, and the status"><figcaption></figcaption></figure>

## If Claude Code shows an error

<table><thead><tr><th width="320">Message</th><th>What to do</th></tr></thead><tbody><tr><td><code>API Error: 401 Unknown API key</code></td><td>Check <code>ANTHROPIC_AUTH_TOKEN</code>. Use your AI Hub key, not your Anthropic key.</td></tr><tr><td><code>API Error: 403 Your access groups do not include this model</code></td><td>Check that both model names are set and match names in AI Hub. If you switched models with <code>/model</code>, switch to a model that the user can call.</td></tr><tr><td><code>There's an issue with the selected model</code></td><td>Check <code>ANTHROPIC_BASE_URL</code>. Remove any <code>/v1</code> that you added to the end.</td></tr></tbody></table>

A request with a wrong key doesn't appear on the **Activity** page.

## Next steps

* [Set a budget](../manage-spend/budgets.md) for the `claude-code` key.
* [Use Cursor with AI Hub](cursor.md).
* [Use Codex with AI Hub](codex.md).
