---
hidden: true
noIndex: true
description: Send AI Hub budget alerts to Slack or another tool with a webhook, test the delivery, and verify that each alert you receive comes from AI Hub.
---

# Configure budget alerts

AI Hub can notify another system when a budget crosses a threshold. Alerts are sent to a webhook, which is a URL that receives an HTTP `POST` request.

You configure the following two items:

* A webhook, which says where alerts go.
* A threshold on each budget, which says when to send one.

## Overview

* **Outcome.** A webhook receives a message when a budget crosses a threshold.
* **Use this when.** You want to know before a budget runs out.
* **Not covered here.** For related tasks, see [Set budgets](budgets.md "mention") and [Review usage](usage.md "mention").

## Prerequisites

Before you begin, ensure you have the following:

* A public HTTPS URL that accepts `POST` requests. AI Hub rejects `http` URLs and private addresses.

## Add a webhook

1. Click **Alerts**.
2. Click **Add webhook**.
3. In the **Name** field, enter a name.
4. In the **URL** field, enter the address that receives alerts.

    <figure><img src="../.gitbook/assets/add-webhook.png" alt="Add webhook form with a name, a URL, and the optional signing and authentication credentials."><figcaption></figcaption></figure>

5. Optional: In the **Signing credential** field, select a bearer token credential, or click **New credential**. AI Hub signs each alert with the token.
6. Optional: In the **Authentication** field, select the credential that your receiver requires: a bearer token, basic authentication, or an API key. It needs to be different from the signing credential.
7. Click **Add webhook**.

## Set a threshold

1. Open the budget that you want alerts for. See [Set a budget](budgets.md#set-a-budget "mention").
2. In the **Alert at** field, enter percentages of the limit, such as `50, 80, 100`.
3. Click **Set budget**.

AI Hub sends each threshold once per budget period. If spend crosses several thresholds at once, it sends only the highest. If you reset the spend or change the limit, the thresholds send again.

## Test the webhook

1. Click **Alerts**.
2. Open the webhook's menu.
3. Click **Send a test**.

The test uses the saved settings, and it works even when the webhook is paused.

## What AI Hub sends

By default, the body is JSON, in the following form:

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

The body includes the following fields:

* `owner.type`. This is what the budget is on. `KEY` is an API key, `PRINCIPAL` is a user or agent, `TEAM` is a team, and `HUB` is all of AI Hub.
* `threshold`. This is the percentage that was crossed.
* `spend` and `limit`. These are amounts in US dollars.

A test sends `"event": "test"` with a short message in `data`.

If your receiver expects its own format, such as a Slack message, turn on **Custom body**, and then edit the template.

## Verify the signature

When a webhook has a signing credential, each request has an `X-AIHub-Signature` header:

```text
X-AIHub-Signature: t=<TIMESTAMP>,v1=<SIGNATURE>
```

To check that a request comes from AI Hub, follow these steps:

1. Join the timestamp, a period, and the raw request body: `<TIMESTAMP>.<BODY>`.
2. Compute the HMAC-SHA256 of that string with the signing credential's token as the key.
3. Compare the hexadecimal result with `<SIGNATURE>`.

## Pause or delete a webhook

Choose one of the following actions:

* To stop alerts for a while, open the webhook's menu, and then click **Pause**.
* To remove a webhook, open its menu, click **Delete**, and then confirm.

## Verification

To verify that alerts reach your receiver, follow these steps:

1. Send a test.
2. Open the webhook's page.
3. Check that **Recent deliveries** lists the test as **Delivered**.

## If an alert doesn't arrive

Check the following causes:

* Open the webhook, and check **Recent deliveries**. A failed delivery shows the reason, such as the status that your receiver returned or that it didn't answer in time. AI Hub doesn't retry a failed delivery.
* Check that the webhook isn't paused.
* Check that the budget has a threshold in **Alert at**, and that the threshold hasn't already sent in this period.

## Next steps

* [Set a budget](budgets.md "mention")
* [Review usage](usage.md "mention")
