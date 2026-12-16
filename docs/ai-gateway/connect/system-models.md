---
description: >-
  Add the system models that AI Gateway asks when it routes or checks a request,
  such as detecting personal data or judging how complex a message is.
noIndex: true
---

# Add system models

System models are models that AI Gateway asks when it routes or checks a request. Your apps don't call them, and access groups don't give access to them.

You need one only if a [routing strategy](../routing/routing-strategies.md) or a [guardrail](../guardrails/guardrails.md) reads the content of messages. AI Gateway comes with two, so you can use a rule that reads messages without adding a model first.

{% hint style="warning" %}
When a system model runs on a remote provider, AI Gateway sends message content to that provider when a rule asks it. Choose a provider that you trust with that content.
{% endhint %}

## Overview

Use this page to see the system models that come with AI Gateway, or when a routing rule or guardrail needs a model of your own. A system model answers the rule's question about a message. For the rules that ask system models, see [Define routing strategies](../routing/routing-strategies.md) and [Set up guardrails](../guardrails/guardrails.md).

## System models that come with AI Gateway

A new AI Gateway comes with a remote provider, which Gravitee hosts, and two system models that run on it. A routing strategy or guardrail can use them straight away. The following table lists the models:

<table><thead><tr><th width="220">Model</th><th width="160">Type</th><th>What it does</th><th width="200">Languages</th><th width="140">Input limit</th></tr></thead><tbody><tr><td><strong>Kev 0.8B Decision</strong></td><td>Decision model</td><td>Checks a message against a rule in plain language. It answers yes or no, places the message on ordered levels, or scores it against criteria. Use it for decision guardrails and for routing by complexity or task type.</td><td>English, French, German, Spanish, Italian, Portuguese, and Polish</td><td>8,192 tokens</td></tr><tr><td><strong>BERT Small PII Detection</strong></td><td>Token classifier</td><td>Finds personal, financial, and identity details in a message, such as names, emails, payment cards, and government IDs, and says where each one is. Use it for PII redaction and for routing by personal data.</td><td>English</td><td>512 tokens</td></tr></tbody></table>

Because these models run on a remote provider, AI Gateway sends message content to that provider when a rule asks them.

You can add system models of your own alongside these. You can also delete either model, as described in [Delete a system model](system-models.md#delete-a-system-model).

## Model types

The following table lists the model types:

<table><thead><tr><th width="240">Type</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Token classifier</strong></td><td>Labels parts of a text, for example to find personal data.</td></tr><tr><td><strong>Decision model</strong></td><td>Says whether a rule holds, or places a request on levels such as complexity.</td></tr></tbody></table>

## Add a system model

1. Click **Models**.
2. Click **System models**.
3. Click **Add model**.
4.  Select the type. You can't change it later.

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

## View usage and limits

The remote provider that comes with AI Gateway limits how many requests your organization can send to its models. Each time a guardrail or a routing rule asks one of these models, it uses one check. All the AI Gateways in your organization share the checks.

AI Gateway shows your usage in two places:

* **Billing** shows your plan, what your organization has used of it, and the checks that it has used today. Anyone who can use AI Gateway can open it.
* The **Quota & usage** card on the provider shows more detail. You need permission to update system models to see it.

### View your plan on Billing

Click **Billing**. The page covers your whole organization. It counts what the AI Gateways of all its environments have used.

The following table lists what the page shows:

<table>
    <thead>
        <tr>
            <th width="260">Part</th>
            <th>What it shows</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Plan name</td>
            <td>Your plan, such as <strong>Free</strong> or <strong>Paid</strong>, with a <strong>Your plan</strong> badge.</td>
        </tr>
        <tr>
            <td><strong>Requests this month</strong></td>
            <td>The requests that your AI Gateways have handled this month, the plan's monthly limit, the percentage used, and a progress bar. It also shows when the count resets, at 00:00 UTC. It reads <strong>Not counted yet</strong> until your gateways report their first request. A warning icon appears as you near the limit, and a different icon appears when you reach it.</td>
        </tr>
        <tr>
            <td><strong>Plan limits</strong></td>
            <td>The other limits of your plan, such as <strong>AI Gateways</strong> and <strong>Access keys</strong>, each with the number that you use and the limit. <strong>Request log</strong> shows how long AI Gateway keeps your request log.</td>
        </tr>
        <tr>
            <td><strong>Gravitee-hosted system models</strong></td>
            <td>The checks that your organization has used today. See the following section.</td>
        </tr>
        <tr>
            <td><strong>Upgrade to paid plan</strong></td>
            <td>What the paid plan adds, and an <strong>Upgrade</strong> button that opens the pricing page in a new tab. This card appears only when your plan has a plan to move to. If you can't change the plan, the card tells you to ask an organization admin to upgrade.</td>
        </tr>
    </tbody>
</table>

### View your checks on Billing

1. Click **Billing**.
2. Find the **Gravitee-hosted system models** section.

The section shows the checks used today, such as `212 of 500 checks used today`, with a percentage and a progress bar. It also shows when the checks reset, and the most checks that your organization can use per second. A warning icon appears as you near the limit.

The following table lists the limits for each tier:

<table>
    <thead>
        <tr>
            <th width="220">Tier</th>
            <th>Checks per second</th>
            <th>Checks per day</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Free</td>
            <td>10</td>
            <td>500</td>
        </tr>
        <tr>
            <td>Paid</td>
            <td>100</td>
            <td>50,000</td>
        </tr>
    </tbody>
</table>

Gravitee sets the tier of the Gravitee-hosted models for your organization. The tier badge on the **Quota & usage** card shows which limits apply. Your organization shares these limits across all its AI Gateways.

The daily count resets 24 hours after the first check of the period, not at a fixed time of day. **Billing** shows when it resets.

The section doesn't appear if your AI Gateway has no remote provider that Gravitee hosts. If AI Gateway can't read your usage, the section reads **Usage of Gravitee-hosted system models can't be read right now.**

### What happens when the checks are used up

When all the checks for the day are used, the section shows a **Checks used up** message, and the following happens until the checks reset:

* A guardrail that uses a model that Gravitee hosts refuses calls.
* A routing rule that asks a model that Gravitee hosts doesn't match, and the request continues. For more information, see [Define routing strategies](../routing/routing-strategies.md).

### View the Quota & usage card

1. Click **Models**.
2. Click **System models**.
3. Scroll to the **Where they run** section.
4. Find the remote provider that comes with AI Gateway, and then click **Edit**.
5. Scroll to the **Quota & usage** card.

The following table lists what the card shows:

<table>
    <thead>
        <tr>
            <th width="220">Item</th>
            <th>What it shows</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Tier badge</td>
            <td>The tier of the Gravitee-hosted models for your organization, such as <strong>Free Tier</strong> or <strong>Paid Tier</strong>.</td>
        </tr>
        <tr>
            <td>Requests used</td>
            <td>The requests used and remaining in the current period, for example <code>400 / 500 requests used (100 remaining)</code>, with a progress bar and the period's name, such as <strong>Daily quota</strong>. The card also shows when the quota resets. If the provider doesn't report the limit or the count, the card says that it's unknown.</td>
        </tr>
        <tr>
            <td>Quota badge</td>
            <td>The percentage of the quota used. The badge turns to a warning at 80% and reads <strong>Quota exhausted</strong> at 100%.</td>
        </tr>
        <tr>
            <td>Burst rate limit</td>
            <td>The most checks that your organization can use per second, for example <code>10 req/s (org-wide)</code>.</td>
        </tr>
        <tr>
            <td>Decision and Classify</td>
            <td>The number of calls that your decision model and your token classifier handled.</td>
        </tr>
    </tbody>
</table>

The card reads the figures from the provider each time you open it. Click **Refresh** to read them again. If the provider can't be reached, the card shows a message in place of the figures.

## Verification

To verify that the system model is available, follow these steps:

1. Click **Models**.
2. Click **System models**.
3. Check that the model appears in the list. A new AI Gateway already lists **Kev 0.8B Decision** and **BERT Small PII Detection**.
4. After a rule uses the model, check the **Used by** column to see where.

## Next steps

Continue with the following task:

* [Create a routing strategy](../routing/routing-strategies.md)
