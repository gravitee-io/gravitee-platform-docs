---
hidden: true
noIndex: true
description: Track what AI Gateway model requests cost this month, which teams, people, keys, and providers spend the most, and which budgets are close to their limit.
---

# Review usage

The **Usage** page shows who is spending, on which provider, and which budgets are close to their limit.

<figure><img src="../.gitbook/assets/usage.png" alt="Usage page with spend summary cards, a table of keys and people, and spend by provider."><figcaption>The page shows spend by team, person, key, and provider.</figcaption></figure>

## Overview

Use this page when you check spend or look for what drives it. It shows which teams, people, keys, and providers cost the most, and which budgets are close to their limit. To act on what you find, see [Set budgets](budgets.md). To hear about it before a limit is reached, see [Configure budget alerts](alerts.md).

## Summary cards

The following table describes the summary cards:

<table>
    <thead>
        <tr>
            <th width="240">Card</th>
            <th>What it shows</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Spent this month</strong></td>
            <td>The cost of model requests so far, compared with the AI Gateway budget if you have one. If the budget's period isn't a month, the card follows that period.</td>
        </tr>
        <tr>
            <td><strong>Heading for</strong></td>
            <td>The expected total if you keep spending at the same pace.</td>
        </tr>
        <tr>
            <td><strong>Over 80% of a budget</strong></td>
            <td>How many budgets are close to their limit or used up. Select the card to filter the table by **Used**.</td>
        </tr>
        <tr>
            <td><strong>Calls</strong></td>
            <td>The number of calls and tokens.</td>
        </tr>
    </tbody>
</table>

## Teams, people, and keys

This table lists the most used first. Each row is counted over its own budget period, or over the current month if it has no budget. Periods follow the calendar in UTC. Each row shows its calls and tokens, spend, budget, the share used, and **Heading for**. Choose one of the following actions:

* To narrow the table, search by name or use the **Level**, **Team**, and **Used** filters. The **Team** filter appears when AI Gateway has teams.
* To limit a row's spend, open its menu, and then click **Set budget**.

## By provider

This table shows calls, tokens, spend, and share for each provider connection in the current calendar month.

## Reset a period's spend

Reset the spend to let requests through again without raising the limit. Only a row that has its own budget offers this action.

1. Click **Spend**.
2. Click **Usage**.
3. Open the menu of the row.
4. Click **Reset this period's spend…**.
5. Click **Reset spend**.

The budget counts from zero again until the period ends. You can't undo this.

## Verification

To verify that the spend is reset, follow these steps:

1. Click **Spend**.
2. Click **Usage**.
3. Check that the row's spend counts from the reset.

## How to read the numbers

The following points explain how to read the numbers:

* Rows don't add up to the total. A team's figure includes its members, and a member's figure includes their keys.
* Without a budget, a team, user, or agent is counted from their API keys only. Calls made by signing in count once the row has a budget.
* **Heading for** assumes that the pace so far holds.
* Someone who changes team leaves their earlier calls with the old team.
* The figures refresh every 30 seconds.

## If spend looks too low

A model without both an input price and an output price costs $0. Set the prices in [Connected models](../connect/connected-models.md#change-a-models-name-or-price).

## Next steps

Continue with one of the following tasks:

* [Set a budget](budgets.md)
* [Get alerts before a budget runs out](alerts.md)
