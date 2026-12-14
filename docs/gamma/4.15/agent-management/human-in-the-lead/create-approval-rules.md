---
hidden: false
noIndex: false
description: Create approval rules that hold matching MCP tool calls until an approver decides. Follow the steps to set the tools, conditions, and approvers.
---

# Create approval rules

## Overview

* **Outcome.** An approval rule that decides which MCP tool calls need a person's approval. It names the tools to hold, optional conditions on their arguments, and the people who can approve.
* **Use this when.** You want an approver to decide on certain tool calls before they run.
* **Not covered here.** A rule holds calls only once human approval is on for the proxy. See [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md). To notify approvers, see [Set up approval notifications](set-up-approval-notifications.md). To approve or reject a held call, see [Decide on held tool calls](decide-on-held-tool-calls.md).

## Prerequisites

Before you begin, ensure you have met the following requirements:

* The requirements in [Human In the Lead](README.md#before-you-start).
* The permission to create approval rules. Without it, the **Add rule** button is not available.

## Create a rule

To create a rule, complete the following steps:

1. Open **Human In the Lead**.
2. Click **Rules**.
3. Click **Add rule**.

    <!-- TODO: one screenshot per task — see style-guide/05-formatting-and-document-structure/images-and-figures.md -->
    <figure><img src="../.gitbook/assets/gamma-hitl-rule-form.png" alt="The New approval rule form with Name, Description, Tools, Argument conditions, Rule access, Approval ownership, Notifications, Time to decide, Priority, and Enabled"><figcaption></figcaption></figure>

4. Complete the form.
5. Click **Create rule**.

The following table describes the fields of the form:

| Field | What to enter |
| --- | --- |
| **Name** | Required. A short name, such as `Large transfers`. |
| **Description** | Optional. Why the rule exists. |
| **Tools** | Required. Choose **Catalog tools**, which are the tools your MCP Proxies expose, or **Name pattern**. |
| **Argument conditions** | Optional. One row per test: an argument, an operator, and a value. Example: `amount` **greater than** `1000`. All rows must hold. |
| **Rule access** | Required. Only these people see this rule and can edit, enable, or delete it. A group includes every member. |
| **Approval ownership** | Required. Only these people see the request in the Inbox and can approve or reject it. Add yourself to decide your own test requests. |
| **Time to decide (seconds)** | How long approvers have before the request expires. Default 900. Minimum 30. |
| **Time to run after approval (seconds)** | How long the agent has to run an approved call. Default 3600. Minimum 60. |
| **Priority** | Administrators only. Rules with a lower number are checked first. Other users get 100. |
| **Notifications** | Optional. See [Set up approval notifications](set-up-approval-notifications.md). |
| **Enabled** | On by default. A disabled rule is kept but holds nothing. |

## Verification

To confirm that the rule was created, complete the following steps:

1. Check that the **Rule created** message appears.
2. On the **Rules** page, check that the rule is listed and that **Enabled** is on.
3. Wait until the rule no longer shows **Not published yet** or **Not published since**. While one of them shows, the gateways don't hold this version of the rule yet.

<figure><img src="../.gitbook/assets/gamma-hitl-rules.png" alt="The Rules page with the list of approval rules"><figcaption><p>The Rules page lists the approval rules, including the one you created.</p></figcaption></figure>

## Match tools by name

With **Name pattern**, enter an exact tool name, such as `refund_order`. Only administrators can use `*` as a wildcard, such as `refund_*`, or `|` between alternatives:

```text
refund_order|issue_credit
```

Other users can choose one catalog tool or one exact name.

## How a call is matched

Rules are checked from the lowest **Priority** number to the highest. The first rule that matches holds the call, and later rules are not checked.

If a condition can't be evaluated, for example a number test on a text value, the call is held for approval as if the rule matched.

## Next steps

- [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md). A rule holds calls only once this is on.
- [Set up approval notifications](set-up-approval-notifications.md)
