---
hidden: true
noIndex: true
description: Add the system models that AI Hub asks when it routes or checks a request, such as detecting personal data or judging how complex a message is.
---

# Manage system models

System models are models that AI Hub asks when it routes or checks a request. Your apps can't call them, and access groups can't give access to them.

You need one only if a [routing strategy](../control-requests/routing-strategies.md "mention") or a [guardrail](../control-requests/guardrails.md "mention") reads the content of messages.

{% hint style="warning" %}
AI Hub sends message content to a system model when a rule asks it. Choose a provider that you trust with that content.
{% endhint %}

## Overview

* **Outcome.** A system model that a routing strategy or guardrail can ask about a message.
* **Use this when.** A routing rule or guardrail reads the content of messages.
* **Not covered here.** For related tasks, see [Manage routing strategies](../control-requests/routing-strategies.md "mention") and [Manage guardrails](../control-requests/guardrails.md "mention").

## Model types

The following table lists the model types:

<table>
    <thead>
        <tr>
            <th width="240">Type</th>
            <th>What it does</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Token classifier</strong></td>
            <td>Labels parts of a text, for example to find personal data.</td>
        </tr>
        <tr>
            <td><strong>Decision model</strong></td>
            <td>Says whether a rule holds, or places a request on levels such as complexity.</td>
        </tr>
    </tbody>
</table>

The console also offers **Text classifier** and **Embedding model**. Routing strategies and guardrails don't use them.

## Add a system model

1. Click **System models**.
2. Click **Add model**.
3. Select the type. You can't change it later.

    <figure><img src="../.gitbook/assets/system-model-type.png" alt="Add model wizard showing the four model types."><figcaption></figcaption></figure>

4. Click **Next: where it runs**.
5. Select an existing remote provider, or **A new remote provider**. For a new one, choose the vendor, enter a name, and select a credential if the vendor needs one. You can't change where a model runs later.
6. Click **Next: model**.
7. Fill in the model's settings and a name. For a token classifier, also match its labels to categories.
8. Continue to the review.
9. Click **Add model**.

Alternatively, add a system model from the routing rule that needs it.

## Delete a system model

1. Open the model's menu.
2. Click **Delete**.
3. Confirm.

You can't delete a model that a routing strategy or guardrail uses. Remove it from those rules first.

## Verification

To verify that the system model is available, follow these steps:

1. Click **System models**.
2. Check that the model appears in the list.
3. After a rule uses the model, check the **Used by** column to see where.

## Next steps

* [Create a routing strategy](../control-requests/routing-strategies.md "mention")
