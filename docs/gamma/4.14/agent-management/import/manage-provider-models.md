---
hidden: false
noIndex: false
description: Manage provider models to add, edit, and remove the models a provider serves. Follow the steps to enter a model by hand and set its prices.
---

# Manage provider models

The **Models** section of a provider page lists the models the provider serves. Each row shows the **Name**, the **Upstream model ID**, the **Price**, and the **Origin** of the model. A model you enter yourself has the origin **Entered by hand**.

## Prerequisites

Before you manage models, create the provider. See [Add a provider](add-a-provider.md).

## Add models by hand

To add models by hand, complete the following steps:

1. In the Gamma console, open **Agent Management**.
2. Under **Connect**, click **Providers**, and then click the name of the provider.
3. In the **Models** section, click **Add models**.
4. In **Add models manually**, enter the **Model name** and the **Upstream model ID**. The upstream model ID is the identifier that the service expects.
5. Enter the **Input price** and the **Output price**, in USD per 1M tokens.
6. Optionally, enter the **Cache read price** and the **Cache write price**, in USD per 1M tokens, and a **Description**.
7. To add more models, click **Add another model**, and repeat steps 4 to 6.
8. Click **Add** with the number of models, for example **Add 1 model**.

## Edit a model

To edit a model, complete the following steps:

1. In the **Models** section, click the actions menu of the model.
2. Click **Edit**.
3. In **Edit model**, change the **Model name**, **Upstream model ID**, prices, or **Description**.
4. Click **Save**.

## Remove a model

To remove a model, complete the following steps:

1. In the **Models** section, click the actions menu of the model.
2. Click **Remove**.
3. In the **Remove this model?** dialog, confirm the removal.

## Verification

To verify the models work as expected, follow these steps:

1. Check that the model appears in the **Models** section with the name, upstream model ID, and price you entered.
2. After an edit, check that `Saved <model name>` is shown, and that the row shows your changes.
