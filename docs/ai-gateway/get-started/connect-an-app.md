---
hidden: true
description: >-
  Connect your app to AI Gateway. Get an API key and the address, use them with
  curl, Python, or JavaScript, and share the setup with a teammate.
noIndex: true
---

# Connect an app

AI Gateway gives all your apps one OpenAI-compatible endpoint. To connect an app, point it at that endpoint with an AI Gateway API key and the name of a model.

If your code already uses an OpenAI SDK, change only the base URL, the API key, and the model name.

## Overview

Your code needs the following three things to call a model through AI Gateway: the endpoint, an AI Gateway API key, and a model name. Use this page when you have a connected model and want your code to call it. For coding tools, see [Connect Claude Code](claude-code.md), [Connect Cursor](cursor.md), and [Connect Codex](codex.md). To manage the key, see [Issue API keys](../control/api-keys.md).

## Prerequisites

Before you begin, ensure you have the following:

* A connected model. If you don't have one yet, complete [Send your first request](quickstart.md).
* A user or agent with access to the model.

## Get an API key

1. Click **Access**.
2. Click **Access keys**.
3.  Click **Create key**.

    <figure><img src="../.gitbook/assets/connect-an-app-create-key.png" alt="Create key panel with the Name, User or agent, Key budget, and Expires fields."><figcaption></figcaption></figure>
4. In the **Name** field, enter the app or device that uses the key.
5. In the **User or agent** field, select the user or agent that the app calls as.
6. In the **Expires** field, select when the key expires. The default is 90 days, unless your administrator changed it.
7. Click **Create key**.
8. In the **Key created** dialog, click **Copy**.

{% hint style="warning" %}
AI Gateway shows a key only once. Copy it before you close the dialog.
{% endhint %}

## Find the address

1. Click **Overview**.
2.  In the **Connect to AI Gateway** card, copy the address in the **Models** row.

    <figure><img src="../.gitbook/assets/connect-an-app-address.png" alt="Connect to AI Gateway card on the Overview page with the Models address and the Copy request button."><figcaption></figcaption></figure>

## Use the request in your code

1. To copy a `curl` request, click **Copy request** in the **Connect to AI Gateway** card on the **Overview** page. For Python or JavaScript, use one of the following samples.
2. Add the request to your app.
3. Replace `YOUR_KEY` with your AI Gateway API key.
4. Run your app.

The request has the following form:

{% tabs %}
{% tab title="curl" %}
```bash
curl <AI_GATEWAY_URL>/chat/completions \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_NAME>","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
```
{% endtab %}

{% tab title="Python" %}
Install the OpenAI SDK with `pip install openai`.

```python
from openai import OpenAI

client = OpenAI(base_url="<AI_GATEWAY_URL>", api_key="YOUR_KEY")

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

const client = new OpenAI({ baseURL: "<AI_GATEWAY_URL>", apiKey: "YOUR_KEY" });

const answer = await client.chat.completions.create({
  model: "<MODEL_NAME>",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});
console.log(answer.choices[0].message.content);
```
{% endtab %}
{% endtabs %}

Replace the following placeholders:

* `<AI_GATEWAY_URL>`. This is the address in the **Models** row of the **Connect to AI Gateway** card. Use it as it is, without adding `/v1`.
* `YOUR_KEY`. This is your AI Gateway API key, not your provider API key.
* `<MODEL_NAME>`. This is the name of a model, as it appears on the **Connected models** page.

{% hint style="info" %}
Keep your API key out of your source code. Store it in an environment variable or a secrets manager.
{% endhint %}

If your app receives an error, check the following:

{% hint style="info" %}
* **`401`** **`Send an API key, or a token from the hub's identity provider`.** Your request carries no key. Send your AI Gateway key as `Authorization: Bearer`. AI Gateway also reads the `x-api-key` and `X-Gravitee-Api-Key` headers.
* **`401`** **`Unknown API key`.** AI Gateway has no such key. Check that you copied the whole key, or create a new key.
* **`401`** **`This hub only accepts API keys`.** The value that you sent doesn't start with `aih_`, so it isn't an AI Gateway key. Send your AI Gateway key, not your provider key.
* **`401`** **`Your API key has expired`.** The key passed its expiry date. Edit the key's expiry date, or create a new key. See [Issue API keys](../control/api-keys.md).
* **`401` with your provider's own message, such as `Incorrect API key provided`.** The provider rejected your saved credential. Click **Models**, click **Connected models**, click your connection, and then click **Change credential**.
* **`403`** **`Your access groups do not include this model`.** Use a model that the user or agent can call.
* **`400`** **`the request body carries no model`.** Add a `model` field to the request body.
* **`404`** **`The AI Hub serves no call on this method and path: check the URL, and the client's base URL`.** Check your base URL. Remove any `/v1` that you added to the end.
{% endhint %}

## Share the setup with a teammate

1. Click **Playground**.
2. Click **Show the code**.
3. Click **Copy setup for a teammate**.
4. Send the copied text to your teammate.

The text contains the Models address, the Tools address when AI Gateway has MCP servers, the model name, and a sample `curl` request. It doesn't contain an API key. Your teammate replaces `YOUR_KEY` with their own key.

## Verification

To verify that your app is connected, follow these steps:

1. Run your app.
2. Check that your app receives an answer from the model. If it receives an error, use the notes in [Use the request in your code](connect-an-app.md#use-the-request-in-your-code).

## Next steps

* [Use Claude Code with AI Gateway](claude-code.md)
* [Use Cursor with AI Gateway](cursor.md)
* [Use Codex with AI Gateway](codex.md)
