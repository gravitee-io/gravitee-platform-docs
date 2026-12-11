---
hidden: true
noIndex: true
description: Send AI Gateway budget alerts to Slack or another tool with a webhook, test the delivery, and verify that each alert you receive comes from AI Gateway.
---

# Configure budget alerts

AI Gateway can notify another system when a budget crosses a threshold. Alerts are sent to a webhook, which is a URL that receives an HTTP `POST` request.

You configure the following two items:

* A webhook, which says where alerts go.
* A threshold on each budget, which says when to send one.

## Overview

An alert tells you that a budget is running low before AI Gateway starts refusing requests. Use this page when you want to know before a budget runs out. The alert goes to a webhook when the budget crosses the threshold that you set. To set the limits themselves, see [Set budgets](budgets.md). To see who is spending, see [Review usage](usage.md).

## Prerequisites

Before you begin, ensure you have the following:

* A public HTTPS URL that accepts `POST` requests. By default, AI Gateway rejects `http` URLs, addresses that don't resolve, and private or loopback addresses. An administrator can change this.

## Add a webhook

1. Click **Spend**.
2. Click **Alerts**.
3. Click **Add webhook**.
4. In the **Name** field, enter a name.
5. In the **URL** field, enter the address that receives alerts.
6. In the **Sends** section, keep **Budgets: a threshold crossed** selected. Select at least one option.

    <figure><img src="../.gitbook/assets/add-webhook.png" alt="Add webhook form with a name, a URL, and the optional signing and authentication credentials."><figcaption></figcaption></figure>

7. Optional: In the **Signing credential (optional)** field, select a bearer token credential, or click **New credential**. AI Gateway signs each alert with the token.
8. Optional: In the **Authentication (optional)** field, select the credential that your receiver requires: a bearer token, basic authentication, or an API key. It needs to be different from the signing credential.
9. Click **Add webhook**.

AI Gateway opens the webhook's page. A new webhook is on by default.

{% hint style="info" %}
* **`url must be an https URL`.** Use an HTTPS address.
* **`url's host cannot be resolved`.** Check the address for typos.
* **`url must not point to a private or loopback address`.** Use a public address.
* **`authenticationCredentialId and signingCredentialId name the same credential`.** Choose a different credential for each field.
{% endhint %}

## Set a threshold

1. Open the budget that you want alerts for. See [Set a budget](budgets.md#set-a-budget).
2. In the **Alert at (% of the limit, optional)** field, enter whole percentages from 1 to 100, such as `50, 80, 100`.
3. Click **Set budget**.

AI Gateway sends each threshold once per budget period. If spend crosses several thresholds at once, it sends only the highest. If you reset the spend or change the limit, the thresholds send again. If you remove the budget, its alerts stop.

## Test the webhook

1. Click **Spend**.
2. Click **Alerts**.
3. Open the webhook's menu.
4. Click **Send a test**.

Alternatively, click **Send a test** on the webhook's page. The test uses the saved settings, and it works even when the webhook is paused. A message tells you whether the test was delivered.

## What AI Gateway sends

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

* `owner.type`. This is what the budget is on. `KEY` is an API key, `PRINCIPAL` is a user or agent, `TEAM` is a team, and `HUB` is AI Gateway as a whole.
* `threshold`. This is the percentage that was crossed.
* `spend` and `limit`. These are amounts in US dollars.

A test sends `"event": "test"` with a `message` field in `data`.

If your receiver expects its own format, such as a Slack message, turn on **Custom body**, and then edit the template. The template uses FreeMarker. It starts from a Slack-style example, and you can preview it with a sample event before you save. The template can use `event`, `id`, `at`, `hub.id`, `hub.slug`, `json` (the whole default body), and the fields of `data`.

## Verify the signature

When a webhook has a signing credential, each request has an `X-AIHub-Signature` header:

```text
X-AIHub-Signature: t=<TIMESTAMP>,v1=<SIGNATURE>
```

To check that a request comes from AI Gateway, follow these steps:

1. Join the timestamp, a period, and the raw request body: `<TIMESTAMP>.<BODY>`. The timestamp is in seconds.
2. Compute the HMAC-SHA256 of that string with the signing credential's token as the key.
3. Compare the lowercase hexadecimal result with `<SIGNATURE>`.

Each request also has the `X-AIHub-Event` and `X-AIHub-Delivery` headers.

## Pause or delete a webhook

Choose one of the following actions:

* To stop alerts for a while, open the webhook's menu, and then click **Pause**. To start them again, click **Turn on**.
* To remove a webhook, open its menu, click **Delete…**, and then click **Delete** followed by its name. You can't undo this.

## Verification

To verify that alerts reach your receiver, follow these steps:

1. Send a test.
2. Open the webhook's page.
3. Check that **Recent deliveries** lists the test as **Delivered**.

## If an alert doesn't arrive

Check the following causes:

* Open the webhook, and check **Recent deliveries**. A failed delivery shows the reason, such as `the receiver answered <STATUS>` or `the receiver did not answer in time`. AI Gateway doesn't retry a failed delivery.
* Check that the webhook isn't paused.
* Check that the budget has a threshold in **Alert at**, and that the threshold hasn't already sent in this period.

## Next steps

Continue with one of the following tasks:

* [Set a budget](budgets.md)
* [Review usage](usage.md)
