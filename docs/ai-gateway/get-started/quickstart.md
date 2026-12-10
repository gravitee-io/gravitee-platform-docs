---
hidden: true
noIndex: true
description: Configure AI Gateway and send your first model request. Connect a provider, choose models, create your API key, and run a sample call from your terminal.
---

# Send your first request

This guide takes you from a new AI Gateway account to your first model request. The AI Gateway setup has four steps: **Provider**, **Models**, **Access**, and **First call**.

## Overview

* **Outcome.** You send a model request through AI Gateway and see it counted.
* **Use this when.** You're new to AI Gateway and want to confirm that it works.
* **Not covered here.** For related tasks, see [Connect an app](../connect/connect-an-app.md) and [Set budgets](../manage-spend/budgets.md).

## Prerequisites

Before you begin, ensure you have the following:

* An API key from a model provider, such as OpenAI, Anthropic, or Mistral. The provider bills you for the requests that you send.
* A terminal that can run `curl`.

## Sign up

1. Go to the AI Gateway sign-up page. The page shows **Get started with AI Gateway**.
2. Choose how to sign up:
   * To use an account at another service, click **Continue with Google**, **Continue with GitHub**, or **Continue with Microsoft**.
   * To use email, enter your address in the **Work email** field. Then click **Continue with email**.

When you continue, you accept the terms and the privacy policy that the page links to.

If you already have an account, click **Sign in** instead.

## Start the setup

1. Open AI Gateway. The **Overview** page shows **Make your first model call**.

    <figure><img src="../.gitbook/assets/quickstart-start-setup.png" alt="Overview page with the four setup steps and the Start setup button."><figcaption></figcaption></figure>

2. Click **Start setup**.

To stop partway and return later, click **Finish later**. AI Gateway keeps what you've already created.

## Connect a provider

1. On the **Connect a provider** page, select your provider. To see more providers, click **Show all**.

    <figure><img src="../.gitbook/assets/quickstart-connect-provider.png" alt="Connect a provider page with OpenAI selected and the New credential button."><figcaption></figcaption></figure>

2. If you haven't saved a credential for this provider, click **New credential**. If you have, select it, and then skip to step 6.
3. In the **Name** field, enter a name for the credential.

    <figure><img src="../.gitbook/assets/quickstart-new-credential.png" alt="New credential dialog with the Name and Token fields."><figcaption></figcaption></figure>

4. In the **Token** or **Key** field, paste your provider API key.
5. Click **Create credential**.
6. Click **Next: models**.

If the page shows **Some fields need fixing**, check that you selected a provider and a credential.

## Choose models

Your model list starts empty. Add at least one model.

1. In the **Add a model** field, select a model. Repeat this step for each model that you want to offer.

    <figure><img src="../.gitbook/assets/quickstart-choose-models.png" alt="Choose models page with one model added to the list."><figcaption></figcaption></figure>

2. Click **Next: access**.

To remove a model from the list, click the delete icon for that model.

AI Gateway fills in each model's price, limits, and capabilities from its model catalog. If a model isn't listed, click **Add one that isn't listed**.

## Give yourself access

AI Gateway creates the following items for your first request:

* An access group with your models.
* A user record for you.
* An API key named `default-key`.

1. Review the three items. To change one, click **Change** for that item. The API key expires in 90 days unless you choose another option.

    <figure><img src="../.gitbook/assets/quickstart-give-access.png" alt="Give yourself access page listing the access group, your user, and the API key."><figcaption></figcaption></figure>

2. If the **Your name** field is empty, enter your name.
3. Click **Create and get my key**.

If the step fails, click **Try again**. AI Gateway keeps what it already created.

## Make your first call

1. Under **Your key**, click **Copy**.

    <figure><img src="../.gitbook/assets/quickstart-first-call.png" alt="Make your first call page with the API key, the sample request, and refusal help."><figcaption></figcaption></figure>

   {% hint style="warning" %}
   AI Gateway shows your key only once. If you lose it, click **Get a new secret**. The old secret stops working.
   {% endhint %}

   This is your AI Gateway API key, not your provider API key. Your apps use the AI Gateway key.
2. Store the key somewhere safe.
3. Under **Call it from your code**, click **Copy request**. AI Gateway fills in your key and a model. The sample uses `curl`. For another language, use the **Language** list.
4. Run the request in your terminal. The `curl` request has the following form:

   ```bash
   curl <AI_HUB_BASE_URL>/chat/completions \
     -H "Authorization: Bearer <AI_HUB_API_KEY>" \
     -H "Content-Type: application/json" \
     -d '{"model":"<MODEL_NAME>","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
   ```

   Replace the following placeholders:

   * `<AI_HUB_BASE_URL>`. This is your AI Gateway endpoint.
   * `<AI_HUB_API_KEY>`. This is the key that you copied.
   * `<MODEL_NAME>`. This is the name of a model that you offered.

If the page shows **AI Gateway isn't live yet**, wait about a minute before you run the request.

A successful response contains the model's answer.

{% hint style="info" %}
* **`401` `This hub only accepts API keys` or `Unknown API key`.** AI Gateway doesn't accept your key. Send your AI Gateway key, not your provider key, as `Authorization: Bearer`. AI Gateway keys start with `aih_`. If your key starts with `aih_`, it's mistyped, replaced, or revoked. Use a current key.
* **`401` with your provider's own message, such as `Incorrect API key provided`.** The provider rejected the API key that you saved during setup. Open **Connected models**, click your connection, and then click **Change credential**.
* **`403` `Your access groups do not include this model`.** Use the name of a model that you added during setup.
* **`400` `This request names no model: name the model to call in its body`.** The request body has no `model` field, or AI Gateway can't read the body as JSON. Check that the body is valid JSON and that `model` is the name of a model in AI Gateway.
{% endhint %}

## Verification

To verify that your first call worked, follow these steps:

1. Check that your terminal shows an answer from the model. If it shows an error instead, use the notes in [Make your first call](#make-your-first-call).
2. Open the setup page. After your request arrives, the page shows **AI Gateway is set up**, with the number of calls, tokens, and cost for your key.

<figure><img src="../.gitbook/assets/quickstart-setup-done.png" alt="AI Gateway is set up page showing calls, tokens, cost, and the key name."><figcaption>The setup page after your first request arrives.</figcaption></figure>

{% hint style="info" %}
A failed request also counts as a call, so this page can appear even if your request failed. Check that **Tokens** is above zero.
{% endhint %}

If the page still shows **Waiting for your first call**, check that you sent the request with the key from this setup.

## Next steps

* [Connect an app](../connect/connect-an-app.md)
* [Set a budget](../manage-spend/budgets.md)
