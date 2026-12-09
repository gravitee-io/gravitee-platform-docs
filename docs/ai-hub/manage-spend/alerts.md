---
hidden: true
noIndex: true
description: Send AI Hub budget alerts to Slack or another tool with a webhook, test the delivery, and verify that each alert you receive comes from AI Hub.
---

# Alerts

AI Hub can notify another system when a budget crosses a threshold. Alerts are sent to a webhook, which is a URL that receives an HTTP `POST` request.

You set up two things:

* A webhook, which says where alerts go.
* A threshold on each budget, which says when to send one.

## Prerequisites

* A public HTTPS URL that accepts `POST` requests. AI Hub rejects `http` URLs and private addresses.

## Add a webhook

1. Click **Alerts**, and then click **Add webhook**.
2. In the **Name** field, enter a name.
3. In the **URL** field, enter the address that receives alerts.

   <figure><img src="../.gitbook/assets/add-webhook.png" alt="Add webhook form with a name, a URL, and the optional signing and authentication credentials"><figcaption></figcaption></figure>

4. Optional: In the **Signing credential** field, select a bearer token credential, or click **New credential**. AI Hub signs each alert with the token.
5. Optional: In the **Authentication** field, select the credential that your receiver requires: a bearer token, basic authentication, or an API key. It must differ from the signing credential.
6. Click **Add webhook**.

## Set a threshold

1. Open the budget that you want alerts for. See [Set a budget](budgets.md#set-a-budget).
2. In the **Alert at** field, enter percentages of the limit, such as `50, 80, 100`.
3. Click **Set budget**.

AI Hub sends each threshold once per budget period. If spend crosses several thresholds at once, it sends only the highest. Resetting the spend or changing the limit lets the thresholds send again.

## Test the webhook

1. Click **Alerts**.
2. Open the webhook's menu, and then click **Send a test**.

The test uses the saved settings, and it works even when the webhook is paused.

## What AI Hub sends

By default, the body is JSON:

```json
{
  "id": "<DELIVERY_ID>",
  "event": "budget.threshold",
  "at": "<TIME>",
  "hub": { "id": "<HUB_ID>", "slug": "<HUB_SLUG>" },
  "data": {
    "owner": { "type": "KEY", "id": "<OWNER_ID>", "name": "default-key", "email": null, "team": null },
    "budget": { "id": "<BUDGET_ID>", "name": null, "period": "MONTH", "costLimit": 100 },
    "window": { "period": "MONTH", "cap": false, "from": "<START>", "until": "<END>" },
    "threshold": 80,
    "spend": 80.12,
    "limit": 100
  }
}
```

* `owner.type`: what the budget is on. `KEY` is an API key, `PRINCIPAL` is a user or agent, `TEAM` is a team, and `HUB` is all of AI Hub.
* `threshold`: the percentage that was crossed.
* `spend` and `limit`: amounts in US dollars.

A test sends `"event": "test"` with a short message in `data`.

If your receiver expects its own format, such as a Slack message, turn on **Custom body**, and then edit the template.

## Verify the signature

When a webhook has a signing credential, each request has an `X-AIHub-Signature` header:

```
X-AIHub-Signature: t=<TIMESTAMP>,v1=<SIGNATURE>
```

To check that a request comes from AI Hub:

1. Join the timestamp, a period, and the raw request body: `<TIMESTAMP>.<BODY>`.
2. Compute the HMAC-SHA256 of that string with the signing credential's token as the key.
3. Compare the hexadecimal result with `<SIGNATURE>`.

## Pause or delete a webhook

* To stop alerts for a while, open the webhook's menu, and then click **Pause**.
* To remove a webhook, open its menu, click **Delete**, and then confirm.

## Verification

Send a test. The webhook's page lists it under **Recent deliveries** as **Delivered**.

## If an alert doesn't arrive

* Open the webhook, and check **Recent deliveries**. A failed delivery shows the reason, such as the status that your receiver returned or that it didn't answer in time. AI Hub doesn't retry a failed delivery.
* Check that the webhook isn't paused.
* Check that the budget has a threshold in **Alert at**, and that the threshold hasn't already sent in this period.

## Next steps

* [Set a budget](budgets.md).
* [Review usage](usage.md).
