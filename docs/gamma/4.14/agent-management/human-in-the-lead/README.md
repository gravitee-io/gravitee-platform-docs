---
hidden: false
noIndex: false
description: Hold an agent's MCP tool call until a person approves it. Learn what Human In the Lead does and how to set it up.
---

# Human In the Lead

Hold an agent's MCP tool call until a person approves it. Human In the Lead (HITL) is an approval step you add to an MCP Proxy or MCP Studio.

An approval rule names the tools to hold, optional conditions on the call's arguments, and the people who can approve. When a call matches a rule, the gateway holds it instead of sending it to the tool. An approver approves or rejects it in the Inbox. Calls that match no rule run as usual.

## What it does

Human In the Lead does the following:

- Holds a tool call that matches an approval rule.
- Lets an approver approve the call once, approve matching calls for a set time, or reject it with a reason.
- Tells the agent whether the call is waiting, approved, rejected, or expired.
- Notifies approvers by email or webhook, and keeps a history of every decision.

## How it works

The following table shows what happens when an agent calls a tool:

| Step | What happens |
| --- | --- |
| 1 | An agent calls a tool through an MCP Proxy or MCP Studio. |
| 2 | The gateway checks the call against your approval rules. |
| 3 | If a rule matches, the gateway holds the call. The agent is told the call is waiting and checks back. See [While the call waits](../govern/require-human-approval-for-mcp-tool-calls.md#while-the-call-waits). |
| 4 | An approver approves or rejects the call in the Inbox. |
| 5 | If approved, the call runs and the agent gets the tool's result. If rejected or expired, the call does not run and the agent is told why. |

## Before you start

You need the following:

- The Gravitee Gamma console, with Agent Management.
- APIM 4.14 or later, and a gateway that runs MCP proxy reactor 5.1.0 or later.
- An MCP Proxy or MCP Studio that has a plan.

This page uses the following terms:

| Term | Meaning |
| --- | --- |
| MCP Proxy | A Gravitee API that exposes the tools of an MCP server to agents. |
| MCP Studio | An MCP API that you build in Gravitee from your own tools. |
| Plan | The access rule of an API. It decides how a client authenticates. |
| Caller | The application or client that makes the call. Each approval belongs to one caller. |
| Approver | A person or group you name in a rule. Only approvers can approve or reject its calls. |

## Next steps

- [Create approval rules](create-approval-rules.md)
- [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md)
- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Set up approval notifications](set-up-approval-notifications.md)
- [Review the decision history](review-the-decision-history.md)
