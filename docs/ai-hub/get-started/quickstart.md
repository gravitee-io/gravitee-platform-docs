---
hidden: true
noIndex: true
description: Set up AI Hub and send your first model request. Connect a provider, choose models, create your API key, and run a sample call from your terminal.
---

# Quickstart

This guide takes you from a new AI Hub account to your first model request. The AI Hub setup has four steps: **Provider**, **Models**, **Access**, and **First call**.

## Prerequisites

* An API key from a model provider, such as OpenAI, Anthropic, or Mistral. The provider bills you for the requests that you send.
* A terminal that can run `curl`.

## Sign up

1. Go to the AI Hub sign-up page. The page shows **Get started with AI Hub**.
2. Choose how to sign up:
   * Click **Continue with Google**, **Continue with GitHub**, or **Continue with Microsoft**.
   * Enter your address in the **Work email** field, and then click **Continue with email**.

By continuing, you accept the terms and the privacy policy that the page links to.

If you already have an account, click **Sign in** instead.

## Start the setup

1. Open AI Hub. The **Overview** page shows **Make your first model call**.

   <figure><img src="../.gitbook/assets/quickstart-start-setup.png" alt="Overview page with the four setup steps and the Start setup button"><figcaption></figcaption></figure>

2. Click **Start setup**.

To stop partway and return later, click **Finish later**. AI Hub keeps what you've already created.

## Connect a provider

1. On the **Connect a provider** page, select your provider. To see more providers, click the **Show all** link below the list.

   <figure><img src="../.gitbook/assets/quickstart-connect-provider.png" alt="Connect a provider page with OpenAI selected and the New credential button"><figcaption></figcaption></figure>

2. Click **New credential**. If you already saved a credential for this provider, select it instead, and then skip to step 5.
3. Enter a **Name** for the credential, and then paste your provider API key into the **Token** or **Key** field.

   <figure><img src="../.gitbook/assets/quickstart-new-credential.png" alt="New credential dialog with the Name and Token fields"><figcaption></figcaption></figure>

4. Click **Create credential**.
5. Click **Next: models**.

If the page shows **Some fields need fixing**, check that you selected a provider and a credential.

## Choose models

Your model list starts empty. Add at least one model.

1. In the **Add a model** field, select a model. Repeat this step for each model that you want to offer.

   <figure><img src="../.gitbook/assets/quickstart-choose-models.png" alt="Choose models page with one model added to the list"><figcaption></figcaption></figure>

2. Click **Next: access**.

To remove a model from the list, click the delete icon next to it.

AI Hub fills in each model's price, limits, and capabilities from its model catalog. If a model isn't listed, click **Add one that isn't listed**.

## Give yourself access

AI Hub creates what your first request needs:

* An access group with your models.
* A user record for you.
* An API key named `default-key`.

1. Review the three items. To change one, click **Change** next to it. The API key expires in 90 days unless you pick another option.

   <figure><img src="../.gitbook/assets/quickstart-give-access.png" alt="Give yourself access page listing the access group, your user, and the API key"><figcaption></figcaption></figure>

2. If the **Your name** field is empty, enter your name.
3. Click **Create and get my key**.

If the step fails, click **Try again**. AI Hub keeps what it already created.

## Make your first call

1. Under **Your key**, click **Copy**, and then store the key somewhere safe.

   <figure><img src="../.gitbook/assets/quickstart-first-call.png" alt="Make your first call page with the API key, the sample request, and refusal help"><figcaption></figcaption></figure>

   {% hint style="warning" %}
   AI Hub shows your key only once. If you lose it, click **Get a new secret**. The old secret stops working.
   {% endhint %}

   This is your AI Hub API key, not your provider API key. Your apps use the AI Hub key.
2. Under **Call it from your code**, click **Copy request**. AI Hub fills in your key and a model. The sample uses `curl`. For another language, use the **Language** list.
3. Run the request in your terminal. The `curl` request has the following form:

   ```bash
   curl <AI_HUB_BASE_URL>/chat/completions \
     -H "Authorization: Bearer <AI_HUB_API_KEY>" \
     -H "Content-Type: application/json" \
     -d '{"model":"<MODEL_NAME>","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
   ```

   * `<AI_HUB_BASE_URL>`: your AI Hub endpoint.
   * `<AI_HUB_API_KEY>`: the key that you copied.
   * `<MODEL_NAME>`: the name of a model that you offered.

If the page shows **AI Hub isn't live yet**, wait about a minute before you run the request.

A successful response contains the model's answer.

### If the request fails

<table><thead><tr><th width="320">Status and message</th><th>What to do</th></tr></thead><tbody><tr><td><code>401</code> <code>Unknown API key</code></td><td>AI Hub doesn't recognize your key. Send your AI Hub key, not your provider key, as <code>Authorization: Bearer</code>.</td></tr><tr><td><code>401</code> with your provider's own message, such as <code>Incorrect API key provided</code></td><td>The provider rejected the API key that you saved during setup. Open <strong>Connected models</strong>, click your connection, and then click <strong>Change credential</strong>.</td></tr><tr><td><code>403</code> <code>Your access groups do not include this model</code></td><td>Use the name of a model that you added during setup.</td></tr></tbody></table>

## Verification

After your request arrives, the setup page shows **AI Hub is set up**, with the number of calls, tokens, and cost for your key.

<figure><img src="../.gitbook/assets/quickstart-setup-done.png" alt="AI Hub is set up page showing calls, tokens, cost, and the key name"><figcaption></figcaption></figure>

{% hint style="info" %}
A failed request also counts as a call, so this page can appear even if your request failed. Check that your terminal shows an answer from the model and that **Tokens** is above zero.
{% endhint %}

If the page still shows **Waiting for your first call**, check that you sent the request with the key from this setup.

## Next steps

* [Connect an app](../connect/connect-an-app.md).
* [Set a budget](../manage-spend/budgets.md).
