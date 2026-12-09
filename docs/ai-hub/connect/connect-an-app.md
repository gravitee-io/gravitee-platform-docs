---
hidden: true
noIndex: true
description: Connect your app to AI Hub. Build a request for your model, use it with curl, Python, or JavaScript, and share the setup with a teammate.
---

# Connect an app

AI Hub gives all your apps one OpenAI-compatible endpoint. To connect an app, point it at that endpoint with an AI Hub API key and the name of a model.

If your code already uses an OpenAI SDK, change only the base URL, the API key, and the model name.

## Overview

* **Outcome.** Your app sends requests to a model through AI Hub with an AI Hub API key.
* **Use this when.** You have a connected model and want your code to call it.
* **Not covered here.** For related tasks, see [Connect Claude Code](claude-code.md "mention"), [Connect Cursor](cursor.md "mention"), and [Manage API keys](../control-access/api-keys.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* A connected model. If you don't have one yet, complete the [Send your first request](../get-started/quickstart.md "mention").
* A user or agent with access to the model.

## Build the request

1. Click **Connect an app**.

    <figure><img src="../.gitbook/assets/connect-an-app.png" alt="Connect an app page with the model, sign-in method, and user fields and a sample request."><figcaption></figcaption></figure>

2. In the **Model** field, select the model that your app calls.
3. In the **How the app signs in** field, select **API key**.
4. In the **For** field, select the user or agent that the app calls as. AI Hub shows whether they have access to the model.
5. If you don't have a key for this user or agent, create one:
   1. Click **Create one for** followed by their name.
   2. In the **Name** field, enter the app or device that uses the key.
   3. In the **Expires** field, choose when the key expires. The default is 90 days.
   4. Click **Create key**.

   AI Hub fills the new key into the sample request.

   {% hint style="warning" %}
   AI Hub shows a key only once. Copy it before you leave the page.
   {% endhint %}

## Use the request in your code

1. In the **Language** field, select **curl**, **Python (OpenAI SDK)**, or **JavaScript (OpenAI SDK)**.
2. Click **Copy request**.
3. Add the request to your app.
4. Run your app.

The request has the following form:

{% tabs %}
{% tab title="curl" %}
```bash
curl <AI_HUB_BASE_URL>/chat/completions \
  -H "Authorization: Bearer <AI_HUB_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_NAME>","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
```
{% endtab %}

{% tab title="Python" %}
Install the OpenAI SDK with `pip install openai`.

```python
from openai import OpenAI

client = OpenAI(base_url="<AI_HUB_BASE_URL>", api_key="<AI_HUB_API_KEY>")

answer = client.chat.completions.create(
    model="<MODEL_NAME>",
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
print(answer.choices[0].message.content)
```
{% endtab %}

{% tab title="JavaScript" %}
Install the OpenAI SDK with `npm install openai`.

```javascript
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "<AI_HUB_BASE_URL>", apiKey: "<AI_HUB_API_KEY>" });

const answer = await client.chat.completions.create({
  model: "<MODEL_NAME>",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});
console.log(answer.choices[0].message.content);
```
{% endtab %}
{% endtabs %}

Replace the following placeholders:

* `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page. Use it as it is, without adding `/v1`.
* `<AI_HUB_API_KEY>`. This is your AI Hub API key, not your provider API key.
* `<MODEL_NAME>`. This is the name of the model that you selected.

{% hint style="info" %}
Keep your API key out of your source code. Store it in an environment variable or a secrets manager.
{% endhint %}

## Share the setup with a teammate

1. On the **Connect an app** page, click **Copy setup for a teammate**.
2. Send the copied text to your teammate.

The text contains the endpoint, the model name, and a sample `curl` request. It doesn't contain an API key. Your teammate replaces `YOUR_KEY` with their own key.

## Verification

To verify that your app is connected, follow these steps:

1. Run your app.
2. Check that your app receives an answer from the model.

## If the request fails

Before you send a request, check the message under the **For** field. If AI Hub would refuse the call, the message explains why. The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="320">Message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>The user or agent is deactivated.</td>
            <td>Click the button next to the message, and then activate them.</td>
        </tr>
        <tr>
            <td>The model isn't in any of their access groups.</td>
            <td>Click the button next to the message to change their access.</td>
        </tr>
        <tr>
            <td>A budget is used up.</td>
            <td>Wait until the budget resets, or click <strong>Set budget</strong> and raise the limit.</td>
        </tr>
    </tbody>
</table>

If your app receives an error, the following table lists each error and what to do about it:

<table>
    <thead>
        <tr>
            <th width="320">Status and message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>401</code> <code>Unknown API key</code></td>
            <td>Send your AI Hub key, not your provider key, as <code>Authorization: Bearer</code>.</td>
        </tr>
        <tr>
            <td><code>401</code> with your provider's own message, such as <code>Incorrect API key provided</code></td>
            <td>The provider rejected your saved credential. Open <strong>Connected models</strong>, click your connection, and then click <strong>Change credential</strong>.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>Your access groups do not include this model</code></td>
            <td>Use a model that the user or agent can call.</td>
        </tr>
        <tr>
            <td><code>404</code> <code>The AI Hub serves no call on this method and path</code></td>
            <td>Check your base URL. Remove any <code>/v1</code> that you added to the end.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Use Claude Code with AI Hub](claude-code.md "mention")
* [Use Cursor with AI Hub](cursor.md "mention")
* [Use Codex with AI Hub](codex.md "mention")
