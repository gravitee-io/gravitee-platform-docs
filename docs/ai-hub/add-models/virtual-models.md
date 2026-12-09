---
hidden: true
noIndex: true
description: Give your apps one model name in AI Hub that is backed by several connected models, so a request moves to the next model when the first one fails.
---

# Virtual models

A virtual model is one model name that your apps use, backed by one or more connected models. The first model in the list answers. If it fails, the request moves to the next one. You can change the models without changing your apps.

## Prerequisites

* At least one [connected model](connected-models.md). To use failover, you need two or more.

## Create a virtual model

1. Click **Virtual models**, and then click **New virtual model**.
2. In the **Name** field, enter the name that your apps send as the model, such as `support-assistant`.
3. Click **Next: models**.
4. Select the first model. To add backups, click **Add model**. The order is the order of priority.

   <figure><img src="../.gitbook/assets/virtual-model-models.png" alt="Models step with priority selected, two models in order, and failover turned on"><figcaption></figcaption></figure>

5. Click **Next: access**.
6. Select the access groups that can call the virtual model. An access group that includes every model includes it too.
7. Click **Create virtual model**.

**Priority** is the only way to choose a model. The other options are marked **Coming later**.

Members of the selected access groups can call the virtual model by its name. They don't need separate access to the models behind it.

## Failover

Failover is on by default. A request moves to the next model when the current one times out, is rate limited, or returns a `5xx` error. Other errors go back to your app.

To change this behavior, open **Advanced**:

* **Timeout (ms)**: how long to wait for an answer. By default, the provider connection's timeout applies.
* **Retries per model**: how many times to retry a model before moving on, from 0 to 5.
* **Fails over on**: which failures move the request to the next model.

A model that can't handle a request, such as a text-only model that receives an image, is skipped.

{% hint style="info" %}
Models from different providers can answer differently or support different tools.
{% endhint %}

## Verification

Send a request with the virtual model's name as the model:

```bash
curl -i <AI_HUB_BASE_URL>/chat/completions \
  -H "Authorization: Bearer <AI_HUB_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"model": "support-assistant", "messages": [{"role": "user", "content": "Hello"}]}'
```

* `<AI_HUB_BASE_URL>`: the address under **Endpoint** on the **Connect an app** page.
* `<AI_HUB_API_KEY>`: your AI Hub key.

The `X-AIHub-Model` response header names the model that answered.

## Change or delete a virtual model

* To change the models or failover, open the virtual model, click **Edit**, and then click **Save**.
* To rename it, open **General**. Apps that send the old name are refused, so update them.
* To delete it, open its menu, click **Delete**, and then confirm. If an access group gives it, you also need to type its name. Requests that name it are then refused.

You can't delete a virtual model that a [routing strategy](../control-requests/routing-strategies.md) uses. Change the strategy first.

## If a request is refused

<table><thead><tr><th width="360">Status and message</th><th>What to do</th></tr></thead><tbody><tr><td><code>403</code> <code>Your access groups do not include this model</code></td><td>Give the caller an access group that includes the virtual model.</td></tr><tr><td><code>403</code> <code>No connection offers this model</code></td><td>Edit the virtual model, and select models that a provider connection still offers.</td></tr></tbody></table>

If every model fails, your app receives the answer from the last attempt.

## Next steps

* [Choose models by who calls or what they ask](../control-requests/routing-strategies.md).
