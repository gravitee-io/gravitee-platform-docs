---
hidden: false
noIndex: false
description: Send an email or webhook to approvers when a call is held. Follow the steps to save a notification and attach it to rules.
---

# Set up approval notifications

## Overview

* **Outcome.** Approvers receive an email or a webhook when a call is held, so they don't have to watch the Inbox. You save a notification once, and then attach it to rules. A rule sends to a saved notification only when that rule selects it.
* **Use this when.** You want approvers to learn about a held call without watching the Inbox.
* **Not covered here.** To create the rules that hold calls, see [Create approval rules](create-approval-rules.md). To approve or reject a held call, see [Decide on held tool calls](decide-on-held-tool-calls.md). To change the text of the emails, see [Customize notification templates](../../platform-management/customize-notification-templates.md).

## Prerequisites

Before you begin, ensure you have met the following requirements:

* The requirements in [Human In the Lead](README.md#before-you-start).
* An approval rule to attach the notification to. See [Create approval rules](create-approval-rules.md).
* The permission to view and create notifications. To edit a notification, or to add destinations on a rule, you also need the permission to update notifications.

## Set up approval notifications

To configure approval notifications, complete the following steps:

1. [Create a notification](#create-a-notification)
2. [Attach notifications to a rule](#attach-notifications-to-a-rule)

### Create a notification

1. Open **Human In the Lead**.
2. Click **Notifications**.
3. Click **Add notification**.

    <figure><img src="../.gitbook/assets/gamma-hitl-notification-form.png" alt="The Add notification panel with Name, Notifier, Email list, Events, and Enabled"><figcaption></figcaption></figure>

4. Enter a name.
5. Choose the notifier, either **Default Email Notifier** or **Default Webhook Notifier**.
6. Choose the events that send a notice. Select at least one.
7. Enter the destination, either up to 20 email addresses or one webhook URL that uses http or https.
8. Click **Add notification**.

The following table lists the events that send a notice:

| Event | Sent when |
| --- | --- |
| **Approval required** | A call is held. |
| **Reminder** | The request is still waiting after the interval set on the rule. See [Attach notifications to a rule](#attach-notifications-to-a-rule). |
| **Approved** | An approver approved the request. |
| **Rejected** | An approver rejected the request. |
| **Expired** | The time to decide ran out. |

A disabled notification keeps its settings and sends nothing.

#### Verification

To confirm that the notification was saved, complete the following steps:

1. Check that the **Notification created** message appears.
2. Check that the notification is listed under **Saved notifications**, with the notifier, number of events, and target you entered.
3. Check that its **Enabled** switch is on.

### Attach notifications to a rule

1. Open the rule.
2. Go to its **Notifications** section.
3. Choose one of the options described in the following table:

    | Option | Use it to |
    | --- | --- |
    | **Use a saved notification** | Reuse a notification on many rules. Pick up to 20 per rule. |
    | **Create one on this rule** | Add a destination that only this rule needs. Add up to 10 per rule. |
    | **Disable notifications** | Hold the call without sending a notice. |

4. If you chose **Use a saved notification**, select the destinations this rule uses under **Saved notifications**.
5. If you chose **Create one on this rule**, click **Add**, and then complete the form.
6. To send reminders, under **Schedule**, choose **Remind until someone decides**, and then set **Every** a number of minutes.
7. Click **Save changes**.

By default, **Schedule** is **Notify once**, which sends one notice when the request is created. The **Every** field starts at 10. A request gets at most 10 reminders, and only notifications with the **Reminder** event send them.

#### Verification

To confirm that the notification is attached, complete the following steps:

1. Check that the **Rule updated** message appears.
2. On the **Rules** page, check the **Reminder** column for the rule. It shows **Off**, **Once**, or **Every** followed by the number of minutes.
3. Open the rule again, and check that your notification is selected under **Saved notifications** or listed under **Rule destinations**.

## Verification

To confirm that the task succeeded, complete the following steps:

1. Ensure human approval is on for the proxy. See [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md).
2. Call a tool that the rule matches.
3. Check that the destination receives an **Approval required** notice.

## Next steps

- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Review the decision history](review-the-decision-history.md)
