---
hidden: true
noIndex: true
description: Add the system models that AI Hub asks when it routes or checks a request, such as detecting personal data or judging how complex a message is.
---

# System models

System models are models that AI Hub asks when it routes or checks a request. Your apps can't call them, and access groups can't give access to them.

You need one only if a [routing strategy](../control-requests/routing-strategies.md) or a [guardrail](../control-requests/guardrails.md) reads the content of messages.

{% hint style="warning" %}
AI Hub sends message content to a system model when a rule asks it. Choose a provider that you trust with that content.
{% endhint %}

## Model types

<table><thead><tr><th width="240">Type</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Token classifier</strong></td><td>Labels parts of a text, for example to find personal data.</td></tr><tr><td><strong>Decision model</strong></td><td>Says whether a rule holds, or places a request on levels such as complexity.</td></tr></tbody></table>

The console also offers **Text classifier** and **Embedding model**. Routing strategies and guardrails don't use them.

## Add a system model

1. Click **System models**, and then click **Add model**.
2. Select the type. You can't change it later.

   <figure><img src="../.gitbook/assets/system-model-type.png" alt="Add model wizard showing the four model types"><figcaption></figcaption></figure>

3. Click **Next: where it runs**.
4. Select an existing remote provider, or **A new remote provider**. For a new one, choose the vendor, enter a name, and select a credential if the vendor needs one. You can't change where a model runs later.
5. Click **Next: model**.
6. Fill in the model's settings and a name. For a token classifier, also match its labels to categories.
7. Continue to the review, and then click **Add model**.

You can also add a system model from the routing rule that needs it.

## Verification

The model appears in the list. After a rule uses it, the **Used by** column shows where.

## Delete a system model

1. Open the model's menu, and then click **Delete**.
2. Confirm.

You can't delete a model that a routing strategy or guardrail uses. Remove it from those rules first.

## Next steps

* [Create a routing strategy](../control-requests/routing-strategies.md).
