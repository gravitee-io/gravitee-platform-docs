---
description: >-
  Set spending limits in AI Gateway for your whole account, a team, a user, an
  agent, or a single API key, and learn what happens when one runs out.
noIndex: false
---

# Set budgets

A budget is a limit in US dollars on what model requests can cost over a period. When a budget is used up, AI Gateway refuses further requests until the budget resets or you raise it.

<figure><img src="../.gitbook/assets/budgets.png" alt="Budgets page with the AI Gateway budget, team budgets, and presets."><figcaption><p>The page shows the AI Gateway budget, team budgets, and presets.</p></figcaption></figure>

## Overview

Use this page when you need to cap what model requests cost. A budget applies to AI Gateway as a whole, a team, a user or agent, or an API key. When any one budget that applies to a request is used up, AI Gateway refuses the request. To see who is spending, see [Review usage](usage.md). To hear about a budget before it runs out, see [Configure budget alerts](alerts.md).

## How budgets work

The following points describe how budgets work:

* A budget applies to AI Gateway as a whole, a team, each member of a team, a user or agent, or an API key.
* Every budget that applies to a request counts its full cost. A request is refused as soon as any one of them is used up.
* Budgets reset on calendar boundaries in UTC: each hour, at midnight, on Monday, or on the first day of the month.
* AI Gateway checks a budget before a request and adds the cost after the response. Spend can go over the limit by the requests already in progress.

## Set a budget

To set a budget, complete the following steps:

1. [Open the budget panel](budgets.md#open-the-budget-panel)
2. [Enter the limits](budgets.md#enter-the-limits)

### Open the budget panel

Choose one of the following options:

* To set a budget on AI Gateway as a whole, click **Spend**, click **Budgets**, and then click **Set budget** on the **AI Gateway budget** card.
* To set a budget on a team, click **Spend**, click **Budgets**, and then click **Set budget** in the team's row. Choose **Team budget** to share one amount, or **Budget per member** to give each member their own limit.
* To set a budget on a user or agent, click **Access**, click **Users and agents**, open their menu, and then click **Set budget…**.
* To set a budget on an API key, click **Access**, click **Access keys**, open the key's menu, and then click **Set budget…**.

### Enter the limits

Complete the following steps:

1. Optional: In the **Start from a preset (optional)** field, select a preset. The field appears when presets exist.
2. In the **Limit (USD)** field, enter the amount.
3.  In the **Every** field, select **Hour**, **Day**, **Week**, or **Month**.

    <figure><img src="../.gitbook/assets/set-budget.png" alt="Set budget panel with the limit, period, daily cap, and alert fields."><figcaption></figcaption></figure>
4. Optional: For a weekly or monthly budget, enter a lower limit in the **Also at most, per day (USD, optional)** field. The lower limit needs to be above 0 and below the main limit.
5. Optional: In the **Alert at (% of the limit, optional)** field, enter whole percentages from 1 to 100, such as `50, 80, 100`. AI Gateway sends alerts to the webhooks that you configure in [Alerts](alerts.md).
6. Optional: Expand **More limits**, and then set **Calls per minute (optional)**. For a weekly or monthly budget, you can also set an hourly limit, and for a monthly budget a weekly limit.
7. Click **Set budget**.

The new limit applies from the gateway's next sync.

{% hint style="info" %}
A request over budget returns a `429` status with a message in the following form:

```
Cost budget exceeded! Limit is $<LIMIT> per <PERIOD>. Current spend: $<SPEND>.
```

In the message, the placeholders mean the following:

* `<LIMIT>`. This is the limit that was reached.
* `<PERIOD>`. This is the budget's period as a number and a unit, such as `1 hours`, `1 days`, `7 days`, or `30 days`.
* `<SPEND>`. This is the amount spent in the period.

The message doesn't say which budget was reached. Check the budgets of the API key, the user or agent, their team, and AI Gateway. Then raise the limit, reset the spend, or wait for the budget to reset.

A `429` message that reads `<LEVEL> request rate exceeded: <N> per minute` means that the **Calls per minute** limit was reached. `<LEVEL>` is the key, user, team, or AI Gateway that reached it.
{% endhint %}

## Change, reset, or remove a budget

Choose one of the following actions:

* To change a budget, click **Set budget** again. The amount already spent still counts.
* To start the current period from zero, open the budget's menu, click **Reset this period's spend**, and then click **Reset spend**. This applies to that budget only. You can't undo this.
* To remove a budget, open its menu, click **Remove budget**, and then confirm. Its alerts stop, and other budgets still apply.

## Reuse limits with presets

If you often set the same limits, create a preset. When you set a budget, select the preset to copy its limits. If you change a preset later, existing budgets stay the same.

1. Click **Spend**.
2. Click **Budgets**.
3. In the **Presets** section, click **New preset**.
4. In the **Name** field, enter a name.
5. Enter the limits.
6. Click **Save**.

## Verification

To verify that the budget is set, follow these steps:

1. Click **Spend**.
2. Click **Budgets**.
3. Check that the AI Gateway budget or the team budget appears with the amount spent in the current period.
4. For a user, agent, or key budget, open the user, agent, or key. Its page shows the budget. These budgets have no row on the **Budgets** page.

## Next steps

Continue with one of the following tasks:

* [Configure alerts](alerts.md)
* [Review usage](usage.md)
