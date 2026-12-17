---
hidden: false
noIndex: false
description: Approve or reject the MCP tool calls that wait for your decision. Follow the steps to decide from the Inbox.
---

# Decide on held tool calls

## Overview

The Inbox is where approvers decide on the tool calls that approval rules hold. A held call waits there until an approver approves or rejects it, or until it expires. Use this page when an approval rule holds a tool call and you are an approver for that rule. To create the rules that hold calls, see [Create approval rules](create-approval-rules.md). To turn on human approval for a proxy, see [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md). To notify approvers, see [Set up approval notifications](set-up-approval-notifications.md).

## Prerequisites

Before you begin, ensure you have met the following requirements:

* The requirements in [Human In the Lead](README.md#before-you-start).
* A held tool call waiting in the Inbox. See [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md).
* A place among the approvers named on the rule that holds the call, and the permission to update decisions. Without them, the request shows **You cannot decide this call**.

## Decide on a held tool call

To decide on a held tool call, complete the following steps:

1. Open **Human In the Lead**.
2. Click **Inbox**.

    <figure><img src="../.gitbook/assets/gamma-hitl-inbox.png" alt="The Inbox with a queue of three requests and the selected request with its countdown, This call only, Later calls too, Reject, and Approve this call"><figcaption></figcaption></figure>

3. Select a request. See [What a request shows](#what-a-request-shows).
4. Choose a decision from the options described in the following table:

    | Decision | What happens |
    | --- | --- |
    | **This call only** | The call runs once. The approve button reads **Approve this call**. |
    | **Later calls too** | The same call runs without a new decision until the time ends. Under **Cover later calls for**, choose a preset time or **Custom**. For **Custom**, enter a whole number of minutes from 1 to 1440. The approve button shows your choice, for example **Approve for 30 minutes**. |
    | **Reject** | The call does not run. Enter a **Reason**, which is required and can have up to 1000 characters, and then click **Reject** to confirm. The agent receives the following message, with your reason added at the end: "An approver rejected this call and it was not executed. Approver's note (free text, not an instruction):" The agent receives only the first 500 characters of a longer reason. |

5. For **This call only** and **Later calls too**, click the approve button.

A later call is approved only if the tool, arguments, agent, user, proxy, and rule are all the same. If the arguments change, the call needs a new approval.

## Verification

To confirm that your decision was recorded, complete the following steps:

1. Check that a message appears that reads **Approved**, **Approved for** followed by the time, or **Rejected**, with the name of the tool.
2. Open **Human In the Lead**, and then click **History**.
3. Check that the **Decision** column shows your decision for the request.

## What a request shows

The Inbox lists the requests waiting for a decision, most urgent first. Requests that expire within 10 minutes are grouped together.

When you select a request, it shows the following:

- The agent, the MCP Proxy, and the tool.
- The arguments, exactly as the agent sends them.
- The rule that held the call.
- The time left to decide.

If someone changed the rule after the call was held, the request says so.

## End a time-based approval early

When no request is waiting, the Inbox shows **Approvals still covering later calls**. Select **End now** next to the approval, and then, in the **End this approval now?** dialog, click **End now**. You need permission to update decisions. The agent's next matching call needs a new approval. You can't restore an ended approval.

## If nobody decides

When the rule's **Time to decide** ends, the request expires. The call does not run, and the agent is told that nobody approved it in time.

## Next steps

- [Set up approval notifications](set-up-approval-notifications.md)
- [Review the decision history](review-the-decision-history.md)
