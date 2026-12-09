---
hidden: true
noIndex: true
description: Track what AI Hub model requests cost this month, which teams, people, keys, and providers spend the most, and which budgets are close to their limit.
---

# Review usage

The **Usage** page shows who is spending, on which provider, and which budgets are close to their limit.

<figure><img src="../.gitbook/assets/usage.png" alt="Usage page with spend summary cards, a table of keys and people, and spend by provider."><figcaption>The page shows spend by team, person, key, and provider.</figcaption></figure>

## Overview

* **Outcome.** You see who is spending, on which provider, and which budgets are close to their limit.
* **Use this when.** You check spend or look for what drives it.
* **Not covered here.** For related tasks, see [Set budgets](budgets.md "mention") and [Configure budget alerts](alerts.md "mention").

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
            <td>The cost of model requests so far, compared with the AI Hub budget if you have one.</td>
        </tr>
        <tr>
            <td><strong>Heading for</strong></td>
            <td>The expected total if you keep spending at the same pace.</td>
        </tr>
        <tr>
            <td><strong>Over 80% of a budget</strong></td>
            <td>How many budgets are close to their limit or used up.</td>
        </tr>
        <tr>
            <td><strong>Calls</strong></td>
            <td>The number of calls and tokens.</td>
        </tr>
    </tbody>
</table>

## Teams, people, and keys

This table lists the most used first. Each row is counted over its own budget period, or over the current month if it has no budget. Periods follow the calendar in UTC. Choose one of the following actions:

* To narrow the table, search by name or use the **Level** and **Used** filters.
* To limit a row's spend, open its menu, and then click **Set budget**.

## By provider

This table shows calls, tokens, spend, and share for each provider connection in the current calendar month.

## Reset a period's spend

Reset the spend to let requests through again without raising the limit.

1. Click **Usage**.
2. Open the menu of the row.
3. Click **Reset this period's spend**.
4. Click **Reset spend**.

## Verification

To verify that the spend is reset, follow these steps:

1. Click **Usage**.
2. Check that the row shows no spend for the current period.

## How to read the numbers

The following points explain how to read the numbers:

* Rows don't add up to the total. A team's figure includes its members, and a member's figure includes their keys.
* Without a budget, a team, user, or agent is counted from their API keys only.
* Someone who changes team leaves their earlier calls with the old team.
* The figures refresh every 30 seconds.

## If spend looks too low

A model without both an input price and an output price costs $0. Set the prices in [Connected models](../add-models/connected-models.md#change-a-models-name-or-price "mention").

## Next steps

* [Set a budget](budgets.md "mention")
* [Get alerts before a budget runs out](alerts.md "mention")
