---
description: >-
  Connect model providers to AI Gateway, choose the models that you offer, give
  people access to them, and keep names, prices, and credentials current.
noIndex: false
---

# Connect models

A connection is your account at a model provider. Its models join your one AI Gateway endpoint, and callers use them by name. The **Connected models** page lists every model that you offer.

<figure><img src="../.gitbook/assets/connected-models.png" alt="Connected models page listing models by connection, with prices and access groups."><figcaption><p>Each connection groups the models that it offers.</p></figcaption></figure>

## Overview

A connection brings a provider's models to your AI Gateway endpoint. Your apps then call those models by the names and prices that you choose. Use this page when you add a model provider or change what a provider offers. To back one model name with several models, see [Create virtual models](virtual-models.md). For the models that AI Gateway asks itself, see [Add system models](system-models.md). For the keys that your apps send, see [Issue API keys](../control/api-keys.md). For the providers that you can connect, see [Supported model providers](supported-providers.md).

## Prerequisites

Before you begin, ensure you have the following:

* An API key from the model provider.

## Add a connection

1. Click **Models**.
2. Click **Connected models**.
3. Click **Add connection**.
4.  Select your provider. For a provider that isn't listed, select **Other**.

    <figure><img src="../.gitbook/assets/add-connection.png" alt="Add a connection page with the provider list, the name field, and the credential field."><figcaption></figcaption></figure>
5. Optional: In the **Name** field, enter a name. Callers never see it.
6. In the **Credential** field, select a saved credential, or click **New credential**. Enter a name and your provider API key, and then click **Create credential**.
7. For **Azure OpenAI**, enter a **Name** and your **Resource URL**. For **Other**, enter a **Name** and the **URL**, which is the part before `/chat/completions`.
8. Click **Next: models**.
9. Select the models to offer. For Azure OpenAI and other endpoints, enter each model name yourself.
10. Click **Next: review**.
11. Click **Add connection**.

{% hint style="info" %}
Connecting a private or self-hosted model with **Other** is an Enterprise feature. To get access, [see AI Gateway pricing](https://www.gravitee.io/pricing/ai-gateway).
{% endhint %}

{% hint style="info" %}
New models can't be called until an access group gives them, unless a group already gives every model.
{% endhint %}

## Give people access to new models

1. Click **Access**.
2. Click **Access groups**.
3. Click the group.
4. In the **Models** section, click **Edit**.
5. Select the models.
6. Click **Save**.

## Add or remove models

Click a connection to open it.

<figure><img src="../.gitbook/assets/connection-details.png" alt="Connection page with its settings, the models offered, and the access groups that use them."><figcaption><p>A connection shows its models and the access groups that use them.</p></figcaption></figure>

Choose one of the following actions:

* To add a model from the provider's catalog, click **Add from catalog**, select the models, and then click **Add models**.
* To add a model that isn't in the catalog, click **Add manually**, enter the model's details, and then click **Add model**. On an **Other** or **Azure OpenAI** connection, the button reads **Add a model**.
* To remove a model, open its menu, click **Remove**, and then click **Save**. In the dialog, click **Save and remove**, followed by the number of models.

AI Gateway shows which access groups and virtual models are affected before you confirm.

{% hint style="warning" %}
A removed model leaves your endpoint immediately. Apps that still use its name are refused.
{% endhint %}

{% hint style="info" %}
* **A connection offers at least one model.** Keep a model, or remove the connection instead.
* **Change the routing strategies first.** A routing strategy still routes to the model. Change the strategy, and then remove the model.
* **Change the Guardians first.** A guardrail still uses the model. Change the guardrail, and then remove the model.
{% endhint %}

## Change a model's name or price

1. Open the model's menu.
2. Click **Edit details**.
3. Change the values that you need, such as **Name callers use**, **Input $ / 1M**, or **Output $ / 1M**.
4. Click **Save**.

If you rename a model, apps that use the old name are refused. Access groups and virtual models follow the new name.

AI Gateway keeps catalog models up to date. It doesn't overwrite a value that you changed. To go back to the catalog's values, click **Use catalog values**.

## Change the provider credential

1. Open the connection.
2. Click **Change credential**.
3. Select or create a credential.
4. Click **Save**.

Your apps keep working, because they call AI Gateway with their access keys.

## Remove a connection

1. Open the connection's menu.
2. Click **Remove connection**.
3. Review what's affected.
4. Click **Remove connection**.

All its models leave your endpoint immediately.

## Compress tool output

The **Token compression** card, above the list of models, shrinks the tool output that agents send back to a model, such as logs and file listings. It is one setting for your whole AI Gateway, so it applies to every model request, after guardrails run. It is off until you turn it on.

You need permission to update models. Without it, the card is read-only. If the card doesn't appear, your AI Gateway doesn't include the compression policy.

To turn on token compression, follow these steps:

1. Click **Models**.
2. Click **Connected models**.
3. In the **Token compression** card, turn on the switch. AI Gateway selects **Remove noise and minor details**, the recommended level.
4. Optional: To choose another level, select it.

AI Gateway applies the setting from the gateway's next sync. To change the level, select another one. To turn compression off, turn off the switch. AI Gateway keeps your level for the next time.

AI Gateway shows the levels that the compression policy offers. The console describes them as follows:

<table><thead><tr><th width="320">Level</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Remove noise</strong></td><td>Drops what the model never reads, such as progress bars, banners, and lines for tests that passed.</td></tr><tr><td><strong>Remove noise and minor details</strong></td><td>Also drops detail that the model rarely uses, such as sizes and dates in file listings, framework lines in stack traces, and linter messages grouped by rule. The console marks this level as recommended.</td></tr><tr><td><strong>Remove noise and minor details, and shorten content</strong></td><td>Also shortens content that the model sometimes needs, such as long result sets, web pages reduced to their text, and very long output. It saves the most, but the model sometimes misses something.</td></tr></tbody></table>

## Verification

To verify that the connection works, follow these steps:

1. Click **Models**.
2. Click **Connected models**.
3. Check that the model appears with its connection marked **Deployed**.
4. To test the model, click the actions button of the model, then click **Try it**. The Playground opens with the model chosen. Paste an access key and send a message. For the steps, see [Try models in the Playground](../test/playground.md).

## Next steps

Continue with one of the following tasks:

* [Create an API key](../control/api-keys.md)
* [Set a budget](../spend/budgets.md)
