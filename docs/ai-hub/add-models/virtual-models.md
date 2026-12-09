---
hidden: true
noIndex: true
description: Give your apps one model name in AI Hub that is backed by several connected models, so a request moves to the next model when the first one fails.
---

# Manage virtual models

A virtual model is one model name that your apps use, backed by one or more connected models. The first model in the list answers. If it fails, the request moves to the next one. Your apps keep the same name when you change the models.

## Overview

* **Outcome.** One model name that moves a request to the next connected model when the first one fails.
* **Use this when.** You want a backup for a model without changing your apps.
* **Not covered here.** For related tasks, see [Manage routing strategies](../control-requests/routing-strategies.md "mention") and [Manage connected models](connected-models.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* At least one [connected model](connected-models.md "mention"). To use failover, you need two or more.

## Create a virtual model

1. Click **Virtual models**.
2. Click **New virtual model**.
3. In the **Name** field, enter the name that your apps send as the model, such as `support-assistant`.
4. Click **Next: models**.
5. Select the first model. To add backups, click **Add model**. The order is the order of priority.

    <figure><img src="../.gitbook/assets/virtual-model-models.png" alt="Models step with priority selected, two models in order, and failover turned on."><figcaption></figcaption></figure>

6. Click **Next: access**.
7. Select the access groups to give access to the virtual model. An access group that includes every model includes it too.
8. Click **Create virtual model**.

**Priority** is the only way to choose a model. The other options are marked **Coming later**.

Members of the selected access groups can call the virtual model by its name. They don't need separate access to the models behind it.

## Failover

Failover is enabled by default. A request moves to the next model when the current one times out, is rate limited, or returns a `5xx` error. Other errors go back to your app.

To change this behavior, open **Advanced** and use the following settings:

* **Timeout (ms)**. This setting sets how long to wait for an answer. By default, the provider connection's timeout applies.
* **Retries per model**. This setting sets how many times to retry a model before moving on, from 0 to 5.
* **Fails over on**. This setting selects which failures move the request to the next model.

A model that can't handle a request, such as a text-only model that receives an image, is skipped.

{% hint style="info" %}
Models from different providers can answer differently or support different tools.
{% endhint %}

## Change or delete a virtual model

Choose one of the following actions:

* To change the models or failover, open the virtual model, click **Edit**, and then click **Save**.
* To rename it, open **General**. Apps that send the old name are refused, so update them.
* To delete it, open its menu, click **Delete**, and then confirm. If an access group gives it, you also need to type its name. Requests that name it are then refused.

You can't delete a virtual model that a [routing strategy](../control-requests/routing-strategies.md "mention") uses. Change the strategy first.

## Verification

To verify that the virtual model works, follow these steps:

1. Send a request with the virtual model's name as the model:

    ```bash
    curl -i <AI_HUB_BASE_URL>/chat/completions \
      -H "Authorization: Bearer <AI_HUB_API_KEY>" \
      -H "Content-Type: application/json" \
      -d '{"model": "support-assistant", "messages": [{"role": "user", "content": "Hello"}]}'
    ```

    Replace the following placeholders:

    * `<AI_HUB_BASE_URL>`. This is the address under **Endpoint** on the **Connect an app** page.
    * `<AI_HUB_API_KEY>`. This is your AI Hub key.

2. Check that the `X-AIHub-Model` response header names the model that answered.

## If a request is refused

The following table lists each message and what to do about it:

<table>
    <thead>
        <tr>
            <th width="360">Status and message</th>
            <th>What to do</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>403</code> <code>Your access groups do not include this model</code></td>
            <td>Give the caller an access group that includes the virtual model.</td>
        </tr>
        <tr>
            <td><code>403</code> <code>No connection offers this model</code></td>
            <td>Edit the virtual model, and select models that a provider connection still offers.</td>
        </tr>
    </tbody>
</table>

If every model fails, your app receives the answer from the last attempt.

## Next steps

* [Choose models by who calls or what they ask](../control-requests/routing-strategies.md "mention")
