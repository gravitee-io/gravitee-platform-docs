---
hidden: true
noIndex: true
description: Give your apps one model name in AI Gateway that is backed by several connected models, so a request moves to the next model when the first one fails.
---

# Manage virtual models

A virtual model is one model name that your apps use, backed by one or more connected models. The first model in the list answers. If it fails, the request moves to the next one. Your apps keep the same name when you change the models.

## Overview

A virtual model gives you a backup for a model without changing your apps. They keep calling one name, and AI Gateway moves the request to the next connected model when the first one fails. For rules that choose between models, see [Manage routing strategies](../routing/routing-strategies.md). To add the models themselves, see [Manage connected models](connected-models.md).

## Prerequisites

Before you begin, ensure you have the following:

* At least one [connected model](connected-models.md). To use failover, you need two or more.

## Create a virtual model

1. Click **Models**.
2. Click **Virtual models**.
3. Click **New virtual model**.
4. In the **Name** field, enter the name that your apps send as the model, such as `support-assistant`.
5. Optional: In the **Description** field, enter a description.
6. Click **Next: models**.
7. Select the first model.
8. To add backups, click **Add model**, and then select the model. The order is the order of priority.

    <figure><img src="../.gitbook/assets/virtual-model-models.png" alt="Models step with priority selected, two models in order, and failover turned on."><figcaption></figcaption></figure>

9. Click **Next: access**.
10. Select the access groups to give access to the virtual model. An access group that includes every model includes it too.
11. Click **Create virtual model**.

**Priority** is the only way to choose a model. The other options are marked **Coming later**.

Members of the selected access groups can call the virtual model by its name. They don't need separate access to the models behind it.

## Failover

Failover is on by default. A request moves to the next model when the current one fails in a way that you choose. Other errors go back to your app.

To change this behavior, use the **Failover** section. Open **Advanced** for the timeout and retries. The settings are:

* **Fail over to the next model**. This switch turns failover on or off.
* **Fails over on**. This setting selects which failures move the request to the next model: **Timeout, 429 and 5xx** (default), **Timeout and 5xx**, or **429 only**.
* **Timeout (ms)**. This setting sets how long to wait for an answer, from 100. By default, the provider connection's timeout applies. You can't set a timeout when **Fails over on** is **429 only**.
* **Retries per model**. This setting sets how many times to retry a model before moving on, from 0 to 5. The default is 0.

A model that can't handle a request, such as a text-only model that receives an image, is skipped.

{% hint style="info" %}
Models from different providers can answer differently or support different tools.
{% endhint %}

If every model fails, your app receives the answer from the last attempt.

## Change a virtual model

Choose one of the following actions:

* To change the models or failover, open the virtual model, click **Edit** on the **Models** or **Failover** card, and then click **Save**.
* To rename it, open the virtual model, click **General**, change the name, and then save. Apps that send the old name are refused, so update them.

## Delete a virtual model

1. Open the virtual model's menu, and then click **Delete**. Alternatively, open the virtual model, click **General**, and then click **Delete virtual model**.
2. If an access group gives it, type its name.
3. Confirm.

Requests that name it are then refused.

{% hint style="info" %}
A [routing strategy](../routing/routing-strategies.md) or a guardrail that uses the virtual model blocks the deletion. Change it first.
{% endhint %}

## Verification

To verify that the virtual model works, follow these steps:

1. Click **Overview**.
2. In the **Connect an app** card, click **Copy request**.
3. Paste the request in a terminal. Replace the model name with the virtual model's name, such as `support-assistant`, and replace `YOUR_KEY` with an AI Gateway key.
4. Send the request.
5. Check that the `X-AIHub-Model` response header names the model that answered.

{% hint style="info" %}
* **`Your access groups do not include this model`.** Give the caller an access group that includes the virtual model.
* **`No connection offers this model`.** Edit the virtual model, and select models that a provider connection still offers.
{% endhint %}

## Next steps

Continue with the following task:

* [Choose models by who calls or what they ask](../routing/routing-strategies.md)
