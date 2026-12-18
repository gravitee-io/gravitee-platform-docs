---
hidden: true
description: >-
  Route Claude Code through AI Gateway. Add your AI Gateway address, API key,
  and model names to Claude Code, and then check the requests in Activity.
noIndex: true
---

# Connect Claude Code

Route Claude Code through AI Gateway to see what it sends and what it costs, without giving it your Anthropic API key.

## Overview

Claude Code sends its requests through AI Gateway with its own key, without your Anthropic API key. Use this page when you want to see what Claude Code sends and what it costs. To limit spend, see [Set budgets](../spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* [Claude Code](https://code.claude.com/docs/en/setup) installed.
* A connected model in AI Gateway for Claude Code to use, and one for its background tasks.
* A user in AI Gateway with access to those models.

## Create a key for Claude Code

Give Claude Code its own key, to revoke it without affecting your other apps.

1. Click **Access**.
2. Click **Access keys**.
3. Click **Create key**.
4. In the **Name** field, enter `claude-code-key`.
5. In the **User or agent** field, select the user who runs Claude Code.
6. Click **Create key**.
7. In the **Key created** dialog, click **Copy**.

{% hint style="warning" %}
AI Gateway shows a key only once. Copy it before you close the dialog.
{% endhint %}

## Point Claude Code at AI Gateway

1. In AI Gateway, click **Overview**.
2. In the **Connect to AI Gateway** card, copy the address in the **Models** row.
3. Open `~/.claude/settings.json`. If the file doesn't exist, create it.
4.  Add the following values to the `env` object. Keep any settings that the file already has.

    ```json
    {
      "env": {
        "ANTHROPIC_BASE_URL": "<AI_GATEWAY_URL>",
        "ANTHROPIC_AUTH_TOKEN": "YOUR_KEY",
        "ANTHROPIC_MODEL": "<MODEL_NAME>",
        "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<HAIKU_MODEL_NAME>"
      }
    }
    ```

    Replace the following placeholders:

    * `<AI_GATEWAY_URL>`. This is the address that you copied from the **Models** row. Use it as it is, without adding `/v1`.
    * `YOUR_KEY`. This is the key that you created for Claude Code.
    * `<MODEL_NAME>`. This is the name of the model for Claude Code's main work, as it appears on the **Connected models** page.
    * `<HAIKU_MODEL_NAME>`. This is the name of the model for background tasks, as it appears on the **Connected models** page.
5. Save the file.
6. Restart Claude Code.

{% hint style="warning" %}
Don't put your key in a project's `.claude/settings.json` file. That file is shared with everyone who clones the project.
{% endhint %}

If Claude Code shows an error, check the following:

{% hint style="info" %}
* **`401`** **`Unknown API key`.** AI Gateway has no such key. Check that you copied the whole key, or create a new key.
* **`401`** **`This hub only accepts API keys`.** The value in `ANTHROPIC_AUTH_TOKEN` doesn't start with `aih_`, so it isn't an AI Gateway key. Use the key that you created for Claude Code.
* **`401`** **`Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [Issue API keys](../control/api-keys.md).
* **`404`** **`The AI Hub serves no call on this method and path: check the URL, and the client's base URL`.** Check `ANTHROPIC_BASE_URL`. Remove any `/v1` that you added to the end.
* **`403`** **`Your access groups do not include this model`.** Set `ANTHROPIC_MODEL` and `ANTHROPIC_DEFAULT_HAIKU_MODEL` to models that the user's access groups include. If you switched models with `/model`, switch to a model that the user can call.
* **`403`** **`No connection offers this model`.** A model name in your settings is a virtual model, and none of the models behind it is connected. Connect one of its models, or set the model names to models that appear on the **Connected models** page.
{% endhint %}

## Verification

To verify that Claude Code uses AI Gateway, follow these steps:

1. In Claude Code, enter `/status`. The **Status** tab shows your AI Gateway address as the **Anthropic base URL**.
2. Send a prompt, such as `Say hello`. Claude Code answers. If Claude Code shows an error instead, use the notes in [Point Claude Code at AI Gateway](claude-code.md#point-claude-code-at-ai-gateway).
3. In AI Gateway, click **Observability**.
4.  Click **Activity**. Your request appears with your user in the **Who** column and the model in the **Asked for** column. Calls that AI Gateway refuses before it lets the caller in, such as a call with a wrong, disabled, or expired key, or a caller with no access group, aren't listed.

    <figure><img src="../.gitbook/assets/claude-code-activity.png" alt="Activity page listing three successful requests with the Who, Asked for, Answered by, and Status columns."><figcaption></figcaption></figure>

## Next steps

* [Set a budget for your Claude Code key](../spend/budgets.md)
* [Use Cursor with AI Gateway](cursor.md)
* [Use Codex with AI Gateway](codex.md)
