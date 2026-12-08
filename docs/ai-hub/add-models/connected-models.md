---
hidden: true
noIndex: true
description: Connect model providers to AI Hub, choose the models that you offer, give people access to them, and keep names, prices, and credentials current.
---

# Connected models

A connection is your account at a model provider. Its models join your one AI Hub endpoint, and callers use them by name. The **Connected models** page lists every model that you offer.

<figure><img src="../.gitbook/assets/connected-models.png" alt="Connected models page listing models grouped by connection, with prices and the access groups that use them"><figcaption></figcaption></figure>

## Prerequisites

* An API key from the model provider.

## Add a connection

1. Click **Connected models**, and then click **Add connection**.
2. Select your provider. For a provider that isn't listed, select **Other**.

   <figure><img src="../.gitbook/assets/add-connection.png" alt="Add a connection page with the provider list, the name field, and the credential field"><figcaption></figcaption></figure>

3. In the **Credential** field, select a saved credential, or click **New credential** and paste your provider API key.
4. Optional: In the **Name** field, enter a name. Callers never see it.
5. For **Azure OpenAI**, enter a **Name** and your **Resource URL**. For **Other**, enter a **Name** and the **URL**, which is the part before `/chat/completions`.
6. Click **Next: models**.
7. Select the models to offer. For Azure OpenAI and other endpoints, enter each model name yourself.
8. Click **Next: review**, and then click **Add connection**.

{% hint style="info" %}
New models can't be called until an access group gives them, unless a group already gives every model.
{% endhint %}

## Give people access to new models

1. Click **Access groups**, and then click the group.
2. Next to **Models**, click **Edit**.
3. Select the models, and then click **Save**.

## Add or remove models

Click a connection to open it.

<figure><img src="../.gitbook/assets/connection-details.png" alt="Connection page with its settings, the models offered, and the access groups that use them"><figcaption></figcaption></figure>

* To add a model from the provider's catalog, click **Add from catalog**, select the models, and then confirm.
* To add a model that isn't in the catalog, click **Add manually**.
* To remove a model, open its menu, click **Remove**, and then click **Save**. Confirm the change.

{% hint style="warning" %}
A removed model leaves your endpoint immediately. Apps that still use its name receive a `403` error. AI Hub shows which access groups and virtual models are affected before you confirm.
{% endhint %}

A connection must offer at least one model. If a routing strategy uses a model, change the strategy before you remove the model.

## Change a model's name or price

1. Open the model's menu, and then click **Edit details**.
2. Change the values that you need, such as **Name callers use**, **Input $ / 1M**, or **Output $ / 1M**.
3. Click **Save**.

If you rename a model, apps that use the old name are refused. Access groups and virtual models follow the new name.

AI Hub keeps catalog models up to date. It doesn't overwrite a value that you changed. To go back to the catalog's values, click **Use catalog values**.

A model without both an input price and an output price costs $0 against your budgets. Add the prices if you want budgets to count it.

## Change the provider credential

1. Open the connection, and then click **Change credential**.
2. Select or create a credential, and then click **Save**.

Your apps don't change, because they use AI Hub keys.

## Remove a connection

1. Open the connection's menu, and then click **Remove connection**.
2. Review what's affected, and then click **Remove connection**.

All of its models leave your endpoint immediately.

## Verification

The model appears on the **Connected models** page with its connection marked **Deployed**. To test it, [connect an app](../connect/connect-an-app.md).

## Next steps

* [Create an API key](../control-access/api-keys.md).
* [Set a budget](../manage-spend/budgets.md).
