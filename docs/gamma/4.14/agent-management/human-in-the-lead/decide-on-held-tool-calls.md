---
hidden: false
noIndex: false
description: Approve or reject the MCP tool calls that wait for your decision. Follow the steps to decide from the Inbox.
---

# Decide on held tool calls

The Inbox is where approvers decide on the tool calls that approval rules hold. A held call waits there until an approver approves or rejects it, or until it expires.

## Open the Inbox

1. Open **Human In the Lead**.
2. Click **Inbox**.

The Inbox lists the requests waiting for a decision, most urgent first. Requests that expire within 10 minutes are grouped together.

<figure><img src="../.gitbook/assets/gamma-hitl-inbox.png" alt="The Inbox with a queue of three requests and the selected request with its countdown, This call only, Later calls too, Reject, and Approve this call"><figcaption><p>The Inbox lists the waiting requests and shows the selected request with its decision options.</p></figcaption></figure>

## Read a request

Select a request to see the following:

- The agent, the MCP Proxy, and the tool.
- The arguments, exactly as the agent will send them.
- The rule that held the call.
- The time left to decide.

If someone changed the rule after the call was held, the request says so.

## Approve or reject a call

Choose one of the following decisions:

| Decision | What happens |
| --- | --- |
| **This call only** | The call runs once. The approve button reads **Approve this call**. |
| **Later calls too** | The same call runs without a new decision until the time ends. Under **Cover later calls for**, choose a preset time or **Custom**. The approve button shows your choice, for example **Approve for 30 minutes**. |
| **Reject…** | The call does not run. A **Reject this call?** dialog asks for a **Reason**, which is required and can have up to 1000 characters. The agent is told the call was rejected and receives the first 500 characters. |

A later call is approved only if the tool, arguments, agent, user, proxy, and rule are all the same. If the arguments change, the call needs a new approval.

## End a time-based approval early

When no request is waiting, the Inbox shows **Approvals still covering later calls**. Select **End now** next to the approval, and then confirm. You need permission to update decisions. The agent's next matching call needs a new approval. You can't restore an ended approval.

## If nobody decides

When the rule's **Time to decide** ends, the request expires. The call does not run, and the agent is told that nobody approved it in time.

## Next steps

- [Set up approval notifications](set-up-approval-notifications.md)
- [Review the decision history](review-the-decision-history.md)
