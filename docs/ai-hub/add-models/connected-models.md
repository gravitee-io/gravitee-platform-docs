---
hidden: true
noIndex: true
description: Connect model providers to AI Hub, choose the models that you offer, give people access to them, and keep names, prices, and credentials current.
---

# Manage connected models

A connection is your account at a model provider. Its models join your one AI Hub endpoint, and callers use them by name. The **Connected models** page lists every model that you offer.

<figure><img src="../.gitbook/assets/connected-models.png" alt="Connected models page listing models by connection, with prices and access groups."><figcaption>Each connection groups the models that it offers.</figcaption></figure>

## Overview

* **Outcome.** Your provider's models are available at your AI Hub endpoint, under the names and prices that you choose.
* **Use this when.** You add a model provider, or change what a provider offers.
* **Not covered here.** For related tasks, see [Manage virtual models](virtual-models.md "mention"), [Manage system models](system-models.md "mention"), and [Manage API keys](../control-access/api-keys.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* An API key from the model provider.

## Add a connection

1. Click **Connected models**.
2. Click **Add connection**.
3. Select your provider. For a provider that isn't listed, select **Other**.

    <figure><img src="../.gitbook/assets/add-connection.png" alt="Add a connection page with the provider list, the name field, and the credential field."><figcaption></figcaption></figure>

4. In the **Credential** field, select a saved credential, or click **New credential** and paste your provider API key.
5. Optional: In the **Name** field, enter a name. Callers never see it.
6. For **Azure OpenAI**, enter a **Name** and your **Resource URL**. For **Other**, enter a **Name** and the **URL**, which is the part before `/chat/completions`.
7. Click **Next: models**.
8. Select the models to offer. For Azure OpenAI and other endpoints, enter each model name yourself.
9. Click **Next: review**.
10. Click **Add connection**.

{% hint style="info" %}
New models can't be called until an access group gives them, unless a group already gives every model.
{% endhint %}

## Give people access to new models

1. Click **Access groups**.
2. Click the group.
3. Next to **Models**, click **Edit**.
4. Select the models.
5. Click **Save**.

## Add or remove models

Click a connection to open it.

<figure><img src="../.gitbook/assets/connection-details.png" alt="Connection page with its settings, the models offered, and the access groups that use them."><figcaption>A connection shows its models and the access groups that use them.</figcaption></figure>

Choose one of the following actions:

* To add a model from the provider's catalog, click **Add from catalog**, select the models, and then confirm.
* To add a model that isn't in the catalog, click **Add manually**.
* To remove a model, open its menu, click **Remove**, and then click **Save**. Confirm the change.

{% hint style="warning" %}
A removed model leaves your endpoint immediately. Apps that still use its name receive a `403` error. AI Hub shows which access groups and virtual models are affected before you confirm.
{% endhint %}

A connection needs at least one model. If a routing strategy uses a model, change the strategy before you remove the model.

## Change a model's name or price

1. Open the model's menu.
2. Click **Edit details**.
3. Change the values that you need, such as **Name callers use**, **Input $ / 1M**, or **Output $ / 1M**.
4. Click **Save**.

If you rename a model, apps that use the old name are refused. Access groups and virtual models follow the new name.

AI Hub keeps catalog models up to date. It doesn't overwrite a value that you changed. To go back to the catalog's values, click **Use catalog values**.

A model without both an input price and an output price costs $0 against your budgets. Add the prices if you want budgets to count it.

## Change the provider credential

1. Open the connection.
2. Click **Change credential**.
3. Select or create a credential.
4. Click **Save**.

Your apps don't change, because they use AI Hub keys.

## Remove a connection

1. Open the connection's menu.
2. Click **Remove connection**.
3. Review what's affected.
4. Click **Remove connection**.

All of its models leave your endpoint immediately.

## Verification

To verify that the connection works, follow these steps:

1. Click **Connected models**.
2. Check that the model appears with its connection marked **Deployed**.
3. To test the model, [connect an app](../connect/connect-an-app.md "mention").

## Next steps

* [Create an API key](../control-access/api-keys.md "mention")
* [Set a budget](../manage-spend/budgets.md "mention")
