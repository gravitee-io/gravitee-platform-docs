---
hidden: true
noIndex: true
description: Set spending limits in AI Hub for your whole account, a team, a user, an agent, or a single API key, and learn what happens when one runs out.
---

# Set budgets

A budget is a limit in US dollars on what model requests can cost over a period. When a budget is used up, AI Hub refuses further requests until the budget resets or you raise it.

<figure><img src="../.gitbook/assets/budgets.png" alt="Budgets page with the AI Hub budget, team budgets, and presets."><figcaption>The page shows the AI Hub budget, team budgets, and presets.</figcaption></figure>

## Overview

* **Outcome.** A spending limit on AI Hub, a team, a user or agent, or an API key.
* **Use this when.** You need to cap what model requests cost.
* **Not covered here.** For related tasks, see [Review usage](usage.md "mention") and [Configure budget alerts](alerts.md "mention").

## How budgets work

The following points describe how budgets work:

* A budget applies to all of AI Hub, a team, each member of a team, a user or agent, or an API key.
* Every budget that applies to a request counts its full cost. A request is refused as soon as any one of them is used up.
* Budgets reset on calendar boundaries in UTC: each hour, at midnight, on Monday, or on the first day of the month.
* AI Hub checks a budget before a request and adds the cost after the response. Spend can go over the limit by the requests already in progress.
* Tool calls don't count against budgets.
* A model without both an input price and an output price costs $0 against budgets. See [Connected models](../add-models/connected-models.md#change-a-models-name-or-price "mention").

## Set a budget

1. Open the budget that you want to set, using one of the following options:
   * To set a budget on all of AI Hub, click **Budgets**, and then click **Set budget** on the **AI Hub budget** card.
   * To set a budget on a team, click **Budgets**, and then click **Set budget** for the team. Choose **Team budget** to share one amount, or **Budget per member** to give each member their own limit.
   * To set a budget on a user or agent, click **Users and agents**, open their menu, and then click **Set budget**.
   * To set a budget on an API key, click **API keys**, open the key's menu, and then click **Set budget**.
2. In the **Limit (USD)** field, enter the amount.
3. In the **Every** field, select **Hour**, **Day**, **Week**, or **Month**.

    <figure><img src="../.gitbook/assets/set-budget.png" alt="Set budget panel with the limit, period, daily cap, and alert fields."><figcaption></figcaption></figure>

4. Optional: Set a lower limit for a shorter period, such as a daily cap on a monthly budget.
5. Optional: In the **Alert at** field, enter percentages of the limit, such as `50, 80, 100`. AI Hub sends alerts to the webhooks that you configure in [Alerts](alerts.md "mention").
6. Optional: Under **More limits**, set **Calls per minute**.
7. Click **Set budget**.

The new limit applies within a few seconds.

## Change, reset, or remove a budget

Choose one of the following actions:

* To change a budget, click **Set budget** again. The amount already spent still counts.
* To start the current period from zero, click **Reset this period's spend** in the budget's menu. You can't undo this.
* To remove a budget, click **Remove budget** in its menu. Other budgets still apply.

## Reuse limits with presets

If you often set the same limits, click **Budgets**, and then click **New preset**. When you set a budget, select the preset to copy its limits. If you change a preset later, existing budgets stay the same.

## Verification

To verify that the budget is set, follow these steps:

1. Click **Budgets**.
2. Check that the budget appears with the amount spent in the current period.

## If a request is refused

A request over budget returns a `429` status with a message in the following form:

```text
Cost budget exceeded! Limit is $<LIMIT> per <PERIOD>. Current spend: $<SPEND>.
```

In the message, the placeholders mean the following:

* `<LIMIT>`. This is the limit that was reached.
* `<PERIOD>`. This is the budget's period. A monthly budget shows `30 days`, although it resets on the first day of the month.
* `<SPEND>`. This is the amount spent in the period.

The message doesn't say which budget was reached. Check the budgets of the API key, the user or agent, their team, and AI Hub. Then raise the limit, reset the spend, or wait for the budget to reset.

A `429` message that mentions the request rate means that the **Calls per minute** limit was reached.

## Next steps

* [Configure alerts](alerts.md "mention")
* [Review usage](usage.md "mention")
