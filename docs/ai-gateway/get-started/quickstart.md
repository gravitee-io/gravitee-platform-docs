---
description: >-
  Configure AI Gateway and send your first model request. Connect a provider,
  choose default controls, copy your API key, and run a sample request from your
  terminal.
noIndex: false
---

# Send your first request

This guide takes you from a new AI Gateway account to your first model request. The setup connects a provider, chooses default controls, and creates your API key. You then send a request from your terminal.

## Overview

Use this guide when you're new to AI Gateway and want to confirm that it works before you set up anything else. By the end, a model request has gone through AI Gateway and come back with an answer. To go further, see [Set budgets](../spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* An API key from a model provider, such as OpenAI, Anthropic, or Mistral. The provider bills you for the requests that you send.
* A terminal that runs `curl`.

## Sign up

1. Go to the [AI Gateway sign-up page](http://ai.cloud.gravitee.io). The page shows **Create your AI Gateway account**.
2. Choose how to sign up:
   * To use an account at another service, click **Sign up with Google** or **Sign up with Microsoft**.
   * To use email, enter your address in the **Email** field. Then click **Sign up with email**.
3. If you signed up with email, on the **Finish creating your account** page, enter your **First name**, **Last name**, **Password**, and **Confirm password**. Then click **Create account**.
4. If you signed up with email, when **Check your email** appears, open the link in the confirmation email.
5. On the **Welcome to Gravitee** page, check the **Gravitee account name**, which is already filled in. Then click **Create account**.

AI Gateway then shows **Setting up your AI Gateway** and opens the **Overview** page when it's ready.

When you continue, you accept the Terms of Use, the Acceptable Use Policy, and the Privacy Policy that the page links to.

If you already have an account, click **Sign in** instead.

## Start the setup

1.  Open AI Gateway if it isn't already open. The **Overview** page shows **Make your first model call**.

    <figure><img src="../.gitbook/assets/quickstart-start-setup.png" alt="Overview page with the Make your first model call heading and the Start setup button."><figcaption></figcaption></figure>
2. Click **Start setup**.

The number of setup steps depends on your provider and your workspace. The steps below cover the common paths.

To stop partway, click **Finish later**. When you connect a provider from the tiles, AI Gateway doesn't save it until you click **Create API key**, so you start again when you return. A custom endpoint is saved at each step.

## Connect a provider

1. On the **Connect your first provider** page, click the tile for your provider.
2.  In the key field, paste your provider API key. For OpenAI, the field is **Your OpenAI API key**. For another provider, the field shows that provider's name. Amazon Bedrock and Azure OpenAI ask for different details, such as a region or a resource URL.

    <figure><img src="../.gitbook/assets/quickstart-connect-provider.png" alt="Connect your first provider page with the Anthropic tile selected and the API key field."><figcaption></figcaption></figure>
3. Click **Test key**. AI Gateway shows **Key works** when the provider accepts the key.
4. In the model list, check the models that you want to offer. The latest models start checked. To see more models, click **Show all** followed by the number of models.
5. Click **Next: Controls**.

{% hint style="info" %}
* **`Pick a provider`.** Click the tile for your provider.
* **`<Provider> refused this key. Check that you copied all of it.`** Paste the whole key again from your provider, and then click **Test key**.
* **`Test the key to continue.`** Click **Test key**.
* **`Pick at least 1 model`.** Check at least one model.
{% endhint %}

### Connect a custom endpoint

{% hint style="info" %}
Connecting a private or self-hosted model is an Enterprise feature. It is not available in the Free tier. To get access, [see AI Gateway pricing](https://www.gravitee.io/pricing/ai-gateway).
{% endhint %}

If you choose **Custom or local** instead of a provider tile, the setup has three steps: **Provider**, **Models**, and **API key**. It has no **Choose default controls** step. To continue, follow these steps:

1. Click the **Custom or local** tile.
2. In the **Name** field, enter a name for the connection.
3. In the **URL** field, enter the address of the endpoint, without `/chat/completions`.
4. In the **Credential** field, select a credential. To create one, click **New credential**, enter a **Name** and a **Token**, and then click **Create credential**.
5. Click **Next: models**.
6. In the **Model** field, enter the name of a model that the endpoint serves. To add more, click **Add another**.
7. Click **Next: access**.

If your workspace already has an access group that allows every model, AI Gateway creates your key and shows **Your API key**. Continue with [Copy your API key](quickstart.md#copy-your-api-key).

Otherwise, AI Gateway shows **Give yourself access**. It creates an access group, adds you to it, and creates your key. To continue, follow these steps:

1. Review the **Access group**, **Your name**, **Your email (optional)**, and key **Name** fields. Change any that you need to.
2. In the **Expires in** field, choose how long the key lasts.
3. Click **Create and get my key**.

AI Gateway then shows **Your API key**. Continue with [Copy your API key](quickstart.md#copy-your-api-key).

## Choose default controls

1. On the **Choose default controls for your gateway** page, review the **Monthly budget**, **Sensitive data**, and **Prompt injection** cards. AI Gateway hides a card when your gateways can't run that control.
2. To change a control, click **Change** on its card. To turn a control off, clear its checkbox.
3. Click **Create API key**.

## Copy your API key

1.  In the **Your API key** dialog, click **Copy**.

    <figure><img src="../.gitbook/assets/quickstart-api-key.png" alt="Your API key dialog with the key name, the key, and the Copy button."><figcaption></figcaption></figure>
2. Store the key somewhere safe.
3. To try the key straight away without a terminal, click **Test in Playground**. It becomes available after you copy the key. The Playground opens with your key and a sample request ready. It doesn't keep the key when you leave the page. To use it again, click **Use a key** and paste the key. For what it does, see [Try models in the Playground](../test/playground.md). To send the request from a terminal instead, continue with the next section.

{% hint style="warning" %}
Copy it now. It isn't shown again. If you lose it, create a new one on the **Access keys** page.
{% endhint %}

This is your AI Gateway API key, not your provider API key. Your apps use the AI Gateway key.

## Send a request from your terminal

1. Click **Overview**.
2.  In the **Connect to AI Gateway** card, click **Copy request**. The request contains your AI Gateway address and a model name.

    <figure><img src="../.gitbook/assets/connect-an-app-address.png" alt="Connect to AI Gateway card on the Overview page with the Models address and the Copy request button."><figcaption></figcaption></figure>
3. Paste the request into your terminal.
4. Replace `YOUR_KEY` with the key that you copied.
5. Run the request.

The `curl` request has the following form:

```bash
curl <AI_GATEWAY_URL>/chat/completions \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_NAME>","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
```

The console fills in the following values:

* `<AI_GATEWAY_URL>`. This is your AI Gateway address.
* `<MODEL_NAME>`. This is the name of a model that you offered.

{% hint style="info" %}
- **`401`** **`Send an API key, or a token from the hub's identity provider`.** The request has no key. Send your AI Gateway key as `Authorization: Bearer`.
- **`401`** **`Unknown API key`.** AI Gateway has no such key. Check that you copied the whole key, or create a new key.
- **`401`** **`This hub only accepts API keys`.** The value that you sent doesn't start with `aih_`, so AI Gateway reads it as a sign-in token, and this hub has no identity provider to check it. Send your AI Gateway key, not your provider key.
- **`401`** **`Your API key has expired`.** The key passed its expiry date. Create a new key on the **Access keys** page.
- **`401` with your provider's own message, such as `Incorrect API key provided`.** The provider rejected the API key that you saved during setup. Click **Models**, click **Connected models**, click your connection, and then click **Change credential**.
- **`403`** **`Your access groups do not include this model`.** Use the name of a model that you added during setup.
{% endhint %}

A successful response contains the model's answer.

## Verification

To verify that your first request worked, follow these steps:

1. Check that your terminal shows an answer from the model. If it shows an error instead, use the notes in [Send a request from your terminal](quickstart.md#send-a-request-from-your-terminal).
2. In AI Gateway, click **Observability**, and then click **Activity**. Your request appears with your user in the **Who** column and the model in the **Asked for** column. It can take up to a minute to appear. Calls that AI Gateway refuses before it lets the caller in, such as a call with a wrong, disabled, or expired key, or a caller with no access group, aren't listed.

## Next steps

* [Try models in the Playground](../test/playground.md)
* [Set a budget](../spend/budgets.md)
* [Route requests by what the message says](../routing/routing-strategies.md)
* [Set up guardrails](../guardrails/guardrails.md)
* [System models that come with AI Gateway](../connect/system-models.md#system-models-that-come-with-ai-gateway)
