---
hidden: false
noIndex: false
description: Send an email or webhook to approvers when a call is held. Follow the steps to save a notification and attach it to rules.
---

# Set up approval notifications

A notification sends an email or a webhook to approvers when a call is held, so they don't have to watch the Inbox. You save a notification once, then attach it to rules.

## Create a notification

1. Go to **Human In the Lead > Notifications** and select **Add notification**.
2. Enter a name.
3. Choose the notifier: **Default Email Notifier** or **Default Webhook Notifier**.
4. Choose the events that send a notice. Select at least one.
5. Enter the destination: up to 20 email addresses, or one webhook URL (http or https).
6. Select **Add notification**.

<figure><img src="../.gitbook/assets/gamma-hitl-notification-form.png" alt="The Add notification panel with Name, Notifier, Email list, Events, and Enabled"><figcaption><p>The Add notification panel</p></figcaption></figure>

| Event | Sent when |
| --- | --- |
| Approval required | A call is held. |
| Reminder | The request is still waiting after the interval set on the rule. See below. |
| Approved | An approver approved the request. |
| Rejected | An approver rejected the request. |
| Expired | The time to decide ran out. |

A disabled notification keeps its settings and sends nothing.

To change the text of the emails, see [Customize notification templates](../../platform-management/customize-notification-templates.md).

## Attach notifications to a rule

Open the rule and go to its **Notifications** section. Choose one option:

| Option | Use it to |
| --- | --- |
| **Use a saved notification** | Reuse a notification on many rules. Pick up to 20 per rule. |
| **Create one on this rule** | Add a destination that only this rule needs. Add up to 10 per rule. |
| **Disable notifications** | Hold the call without sending a notice. |

Under **Schedule**, the default is **Notify once**, when the request is created. To send reminders, choose **Remind until someone decides** and set **Every** a number of minutes. The field starts at 10. A request gets at most 10 reminders, and only notifications with the **Reminder** event send them.

## Verification

Make sure human approval is on for the proxy, then call a tool that the rule matches. The destination receives an **Approval required** notice.

## Next steps

- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Review the decision history](review-the-decision-history.md)
