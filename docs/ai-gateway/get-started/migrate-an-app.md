---
hidden: true
noIndex: true
description: Move an app that calls a model provider directly to AI Gateway. Change the base URL, the API key, and the model name in your OpenAI or Anthropic SDK code.
---

# Move your app to AI Gateway

If your app calls a model provider directly, you move it to AI Gateway by changing three values. Your provider API key stays in AI Gateway.

<!-- Untested: the SDK examples are written from AI Gateway's paths and headers, not run against a hub. -->

## Overview

* **Outcome.** Your app sends its requests through AI Gateway instead of straight to a provider.
* **Use this when.** Your app uses an OpenAI or Anthropic SDK, and you want AI Gateway to sit in front of it.
* **Not covered here.** To build a request from scratch, see [Connect an app](connect-an-app.md).

## Prerequisites

Before you begin, ensure you have the following:

* A connected model. If you don't have one yet, complete the [Send your first request](../get-started/quickstart.md).
* An AI Gateway API key for a user or agent with access to the model. See [Manage API keys](../control-access/api-keys.md).

## What changes

The following table lists the three values that you change:

<table>
    <thead>
        <tr>
            <th width="180">Value</th>
            <th>Before</th>
            <th>After</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Base URL</td>
            <td>The provider's address</td>
            <td>The address under <strong>Endpoint</strong> on the <strong>Connect an app</strong> page</td>
        </tr>
        <tr>
            <td>API key</td>
            <td>Your provider key</td>
            <td>Your AI Gateway key</td>
        </tr>
        <tr>
            <td>Model name</td>
            <td>The provider's model name</td>
            <td>The name of the model in AI Gateway</td>
        </tr>
    </tbody>
</table>

AI Gateway accepts the OpenAI chat completions and responses formats, and the Anthropic messages format. Your requests keep the same shape.

## Move an app that uses the OpenAI SDK

1. Find where your code creates the client.
2. Set the base URL and the API key.
3. Set the model name in each request.

{% tabs %}
{% tab title="Python" %}
```python
from openai import OpenAI

client = OpenAI(base_url="<AI_HUB_BASE_URL>", api_key="<AI_HUB_API_KEY>")

answer = client.chat.completions.create(
    model="<MODEL_NAME>",
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "<AI_HUB_BASE_URL>", apiKey: "<AI_HUB_API_KEY>" });

const answer = await client.chat.completions.create({
  model: "<MODEL_NAME>",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});
```
{% endtab %}
{% endtabs %}

Replace the following placeholders:

* `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page. Use it as it is, without adding `/v1`.
* `<AI_HUB_API_KEY>`. This is your AI Gateway key, not your provider key.
* `<MODEL_NAME>`. This is the name of the model, as it appears in AI Gateway.

{% hint style="info" %}
* **`401` `This hub only accepts API keys` or `Unknown API key`.** AI Gateway doesn't accept the key. Use your AI Gateway key, not your provider key. AI Gateway keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`404` `The AI Gateway serves no call on this method and path`.** Check the base URL. Remove any `/v1` that you added to the end.
* **`403` `Your access groups do not include this model`.** Use a model that the user or agent has access to.
{% endhint %}

## Move an app that uses the Anthropic SDK

1. Find where your code creates the client.
2. Set the base URL and the API key.
3. Set the model name in each request.

{% tabs %}
{% tab title="Python" %}
```python
from anthropic import Anthropic

client = Anthropic(base_url="<AI_HUB_BASE_URL>", api_key="<AI_HUB_API_KEY>")

message = client.messages.create(
    model="<MODEL_NAME>",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ baseURL: "<AI_HUB_BASE_URL>", apiKey: "<AI_HUB_API_KEY>" });

const message = await client.messages.create({
  model: "<MODEL_NAME>",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});
```
{% endtab %}
{% endtabs %}

Use the same placeholders as for the OpenAI SDK. The Anthropic SDK sends the key in the `x-api-key` header, and AI Gateway reads it there.

{% hint style="info" %}
* **`401` `Unknown API key`.** AI Gateway doesn't recognize the key. Use your AI Gateway key, not your Anthropic key. AI Gateway keys start with `aih_`.
* **`404` `The AI Gateway serves no call on this method and path`.** Check the base URL. Remove any `/v1` that you added to the end.
* **`403` `Your access groups do not include this model`.** Use a model that the user or agent has access to.
{% endhint %}

## Verification

To verify that your app uses AI Gateway, follow these steps:

1. Run your app.
2. Check that your app receives an answer.
3. In AI Gateway, click **Activity**.
4. Check that your request appears with the user, the model, and the status `200`.

## Next steps

* [Set a budget for your key](../manage-spend/budgets.md)
* [Review activity](../observe/activity.md)
