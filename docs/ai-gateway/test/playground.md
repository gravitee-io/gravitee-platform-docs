---
description: >-
  Chat with your AI Gateway models in the console. Use an access key to call as
  a user or agent, see what the gateway let through and what it cost, and copy
  the call as code.
noIndex: false
---

# Try models in the Playground

The Playground is a chat in the AI Gateway console. You paste an access key, pick a model, and send a prompt. The gateway answers the way it would for the user or agent that the key belongs to. Next to the answer, the Playground shows what the gateway checked, which model answered, and what the call cost.

## Overview

In this guide, you send a prompt through AI Gateway from the console, read the result of the call, and copy the same request as code for your app. Use the Playground when you want to check that a model, a key, or a control behaves as you expect, without writing a request yourself. Examples are a new connection, a guardrail, or a key that a teammate says doesn't work.

This guide doesn't cover creating keys or connecting apps. To create a key, see [Issue API keys](../control/api-keys.md). To connect an app, see [Connect an app](../get-started/connect-an-app.md).

## Prerequisites

Before you begin, ensure you have the following:

* At least one connected model. The Playground shows **No model to call yet** until you connect one.
* An AI Gateway access key, copied when it was created. The console shows a key once, so the Playground can't look it up for you.
* A role that lets you read models and access keys. Without the first, the console doesn't show the Playground page. Without the second, you can't chat, but you can still copy the call.

## Send a prompt

1.  Click **Playground**.

    <figure><img src="../.gitbook/assets/playground-empty.png" alt="Playground page before a key is in use, with the model field, the Use a key button, and four suggested prompts."><figcaption></figcaption></figure>
2. Click **Use a key**.
3. In the **Key** field, paste your access key.
4. Click **Validate**.
5. In the **Model** field, choose the model to call. The list has two groups: **Virtual models** and **Connected models**. To find a model, type part of its name in the field.
6. Type a prompt in the box. Alternatively, click one of the suggested prompts. A suggested prompt is sent as soon as you click it.
7. Click **Run request**. To end the call early, click **Stop**.

The answer appears as it is written. The Playground keeps the conversation, so each new prompt is sent with the earlier answers. To send from the keyboard, press **Enter**. For a new line, press **Shift+Enter**.

The key stays in the page only. A reload forgets it, and a new key starts a new conversation.

{% hint style="info" %}
* **`This key isn't one of this AI Gateway's.`** Check that you copied the whole key. A key from another environment's AI Gateway doesn't work here.
* **`This key is revoked.`** The gateway refuses a revoked key. Use another key.
* **`This key has expired.`** Rotate the key, or use another one.
* **`This key was rotated.`** Rotating the key replaced it, and the time the old key kept working is over. Use the new key.
* **`<name> is deactivated.`** The gateway refuses every key of a deactivated user or agent. Activate them again, or use another key.
{% endhint %}

If you open the Playground from **Test in Playground** in the setup, or from **Try it in the Playground** after you create a key, the Playground already has the key. It checks the key, then fills the prompt box with **Say hello in one sentence.**

### Open the Playground from a model

You can also open the Playground from other pages in the console:

* On the **Overview** page, click **Open the Playground**. The button appears once you offer at least one model.
* On the **Connected models** page, click **Try it** next to the endpoint address.
* On the **Connected models** page, click the actions button of a model, then click **Try it**.
* On a connection, click the actions button of a model, then click **Try it**.

The two **Try it** actions on a model open the Playground with that model already chosen in the **Model** field. You still paste a key before you can send.

## Read the result of a call

After the gateway answers, the Playground shows a summary under the answer: **Allowed** or **Refused**, the number of tokens, the cost, and the time. Click the summary row to select a call. The **Call** card shows the details of the selected call.

<figure><img src="../.gitbook/assets/playground-answer.png" alt="Playground with an answer and the Call card listing the key, guardrails, routing, answering model, and budgets."><figcaption></figcaption></figure>

The **Call** card lists what happened to the call:

* **Key accepted.** The user or agent the call was made as.
* **Guardians.** What each guardrail did to the prompt or the answer. The card shows **No Guardian ran** when none applied. The console calls guardrails Guardians in some places.
* **Routing.** Which virtual model and routing strategy picked the model, and which model served the call.
* **Answered by.** The model and the connection that answered.
* **Budgets.** The budgets that the call was charged to.

The card also shows the **Cost**, the **Time**, the **Tokens**, and the request ID.

The gateway records a call a moment after it ends. Until then, the card shows **Waiting for the gateway to record the call…**. With several calls in the chat, use **Previous call** and **Next call** to move between them.

The **Chat totals** card adds up the **Messages**, **Tokens**, and **Cost** of the conversation. With a key in use, it also shows the budget of the user or agent that the key belongs to. The budget updates a minute or so after each call.

Playground calls are real calls. The provider charges for them, and the budgets in the **Call** card are charged.

## See a refusal

When the gateway or a provider refuses a call, the answer is replaced by the reason. The call is still listed in the **Call** card.

<figure><img src="../.gitbook/assets/playground-blocked.png" alt="Playground showing a prompt blocked by a guardrail and the Call card with the guardrail result."><figcaption></figcaption></figure>

To see a guardrail work, click the suggested prompt that contains a card number. If a guardrail that detects card numbers is on, the Playground shows **Blocked by** and the guardrail name, and the **Call** card shows that the call never reached a provider.

Some refusals have a button next to the reason. For example, **Change key** opens the key dialog, and **Open** followed by a name opens the user, agent, guardrail, or connection that caused the refusal. The buttons appear only when your role lets you open that page.

The Playground shows these reasons from the gateway:

* **Unknown API key.** Use a key that this AI Gateway knows.
* **Your API key has expired.** Use another key.
* **Your access groups do not include this model.** Add the model to one of the access groups of the user or agent, or choose another model.
* **Your key is limited to access groups you no longer have.** Use another key, or change the access of the user or agent.

The gateway also refuses a call when the user or agent is over a rate limit or a budget. The Playground shows the reason the gateway gave, and the **Call** card shows that the call never reached a provider. A button named **Open** followed by the name of the user or agent and **budget** opens their budget page. The button appears only when your role lets you open that page. A rate limit or budget that the provider reports isn't this refusal. The Playground shows it as a provider refusal, as described next.

When a provider refuses or fails the call, the Playground shows **The provider refused the call.** or **The provider failed the call.**, the connection, the status the provider sent, and its message. For a 401 or 403, check the credential of the connection.

{% hint style="info" %}
* **`The browser couldn't reach the gateway.`** The gateway may not allow calls from the console, or it may be down. Ask your administrator.
* **`The models endpoint isn't live yet, so a real call fails for now.`** Wait until the endpoint is live.
* **`Waiting for the key to reach the gateways: a new key takes a few seconds.`** The Playground retries a new key for a few seconds. If the key is still unknown after that, the gateway refuses it.
{% endhint %}

## Copy the call as code

1. Click **Show the code**.
2. In the **Language** field, choose **curl**, **Python (OpenAI SDK)**, or **JavaScript (OpenAI SDK)**.
3. Click **Copy request**.

<figure><img src="../.gitbook/assets/playground-code.png" alt="Send a request from your app panel with a curl request that uses YOUR_KEY, and the Ready to answer card."><figcaption></figcaption></figure>

The code is a single chat completion request to your AI Gateway address. It uses the model and the prompt that the Playground has, and it doesn't stream. Any OpenAI-compatible SDK works: set its base URL to the address in the panel.

If you validated a key, the panel puts your real key in the code. Keep it to yourself. Without a key, the code has `YOUR_KEY`.

The **Ready to answer** card in the panel shows your AI Gateway address, whether it is live, how many models you offer, and how many users, agents, and keys can call.

To send the setup to a teammate, click **Copy setup for a teammate**. The copied text has the address, the model, and the request. It never includes your key. It always has `YOUR_KEY`, and the text tells your teammate to ask their AI Gateway administrator for a key.

## What the Playground doesn't do

* It sends text only. It has no system prompt, no parameters such as temperature, no tools, and no attachments.
* It limits each answer to 1024 tokens. Use your own app for longer work.
* It has no retry or edit for past prompts. Click **Clear** to start a new conversation. **Clear** ends any call that is running and empties the chat.

## Verification

1. Open the Playground and validate a key.
2. Click the suggested prompt **Say hello in one sentence.**
3. Confirm that the answer shows **Allowed** and that the **Call** card shows **Key accepted** and the model that answered.

## Next steps

Continue with [Set up guardrails](../guardrails/guardrails.md) to add a guardrail and test it in the Playground. To review calls after the fact, see [Review activity](../observe/activity.md).
