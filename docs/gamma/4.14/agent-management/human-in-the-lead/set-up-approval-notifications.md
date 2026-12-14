---
hidden: false
noIndex: false
description: Send an email or webhook to approvers when a call is held. Follow the steps to save a notification and attach it to rules.
---

# Set up approval notifications

A notification sends an email or a webhook to approvers when a call is held, so they don't have to watch the Inbox. You save a notification once, then attach it to rules.

## Create a notification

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

To change the text of the emails, see [Customize notification templates](../../platform-management/customize-notification-templates.md).

## Attach notifications to a rule

Open the rule, and then go to its **Notifications** section. Choose one of the following options:

| Option | Use it to |
| --- | --- |
| **Use a saved notification** | Reuse a notification on many rules. Pick up to 20 per rule. |
| **Create one on this rule** | Add a destination that only this rule needs. Add up to 10 per rule. |
| **Disable notifications** | Hold the call without sending a notice. |

Under **Schedule**, the default is **Notify once**, when the request is created. To send reminders, choose **Remind until someone decides**, and then set **Every** a number of minutes. The field starts at 10. A request gets at most 10 reminders, and only notifications with the **Reminder** event send them.

## Verification

Ensure human approval is on for the proxy, then call a tool that the rule matches. The destination receives an **Approval required** notice.

## Next steps

- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Review the decision history](review-the-decision-history.md)
