---
hidden: true
noIndex: true
description: Add the system models that AI Gateway asks when it routes or checks a request, such as detecting personal data or judging how complex a message is.
---

# Manage system models

System models are models that AI Gateway asks when it routes or checks a request. Your apps don't call them, and access groups don't give access to them.

You need one only if a [routing strategy](../routing/routing-strategies.md) or a [guardrail](../guardrails/guardrails.md) reads the content of messages.

{% hint style="warning" %}
When a system model runs on a remote provider, AI Gateway sends message content to that provider when a rule asks it. Choose a provider that you trust with that content.
{% endhint %}

## Overview

* **Outcome.** A system model that a routing strategy or guardrail can ask about a message.
* **Use this when.** A routing rule or guardrail reads the content of messages.
* **Not covered here.** For related tasks, see [Manage routing strategies](../routing/routing-strategies.md) and [Manage guardrails](../guardrails/guardrails.md).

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

## Add a system model

1. Click **Models**.
2. Click **System models**.
3. Click **Add model**.
4. Select the type. You can't change it later.

    <figure><img src="../.gitbook/assets/system-model-type.png" alt="Add model wizard showing the model types."><figcaption></figcaption></figure>

5. Click **Next: where it runs**.
6. Select where the model runs, such as **On the gateway**, an existing remote provider, or **A new remote provider**. For a new provider, choose the vendor, enter a name, and select a credential if the vendor needs one. You can't change where a model runs later.
7. Click **Next: model**.
8. Fill in the model's settings and a name. For a token classifier, also match its labels to categories.
9. Click **Next: review**.
10. Click **Add model**.

Alternatively, add a system model from the routing rule or guardrail that needs it.

## Delete a system model

1. Click **Models**.
2. Click **System models**.
3. Open **Actions for** the model, and then click **Delete**.
4. Click **Delete**, followed by the model's name.

Deletion is unavailable while a routing strategy or guardrail uses the model. Remove it from those rules first.

## Verification

To verify that the system model is available, follow these steps:

1. Click **Models**.
2. Click **System models**.
3. Check that the model appears in the list.
4. After a rule uses the model, check the **Used by** column to see where.

## Next steps

Continue with the following task:

* [Create a routing strategy](../routing/routing-strategies.md)
