---
hidden: false
noIndex: false
description: Human In the Lead holds an agent's MCP tool call until a person approves it. Learn how it works and when to use it in Gravitee Gamma.
---

# Human In the Lead

Hold an agent's MCP tool call until a person approves it. Human In the Lead (HITL) is an approval step you add to an MCP Proxy or MCP Studio.

An approval rule names the tools to hold, optional conditions on the call's arguments, and the people who can approve. When a call matches a rule, the gateway holds it instead of sending it to the tool. An approver approves or rejects it in the Inbox. Calls that match no rule run as usual.

## Overview

Human In the Lead does the following:

- Holds a tool call that matches an approval rule.
- Lets an approver approve the call once, approve matching calls for a set time, or reject it with a reason.
- Tells the agent whether the call is waiting, approved, rejected, or expired.
- Notifies approvers by email or webhook, and keeps a history of every decision.

In the Gravitee Gamma console, the **Human In the Lead** section has the following pages:

- **Inbox.** Approvers decide on held calls in the Inbox.
- **Rules.** You create and manage approval rules on this page.
- **Notifications.** You save email and webhook destinations on this page.
- **History.** You review every decision on this page.

Use Human In the Lead when a tool call needs a person's approval before it runs. Without an approval rule, every call goes straight through.

## How it works

The following table shows what happens when an agent calls a tool:

<table><thead><tr><th width="80">Step</th><th>What happens</th></tr></thead><tbody><tr><td>1</td><td>An agent calls a tool through an MCP Proxy or MCP Studio.</td></tr><tr><td>2</td><td>The gateway checks the call against your approval rules.</td></tr><tr><td>3</td><td>If a rule matches, the gateway holds the call. The agent is told the call is waiting and checks back. See <a href="../govern/require-human-approval-for-mcp-tool-calls.md#while-the-call-waits">While the call waits</a>.</td></tr><tr><td>4</td><td>An approver approves or rejects the call in the Inbox.</td></tr><tr><td>5</td><td>If approved, the call runs and the agent gets the tool's result. If rejected or expired, the call does not run and the agent is told why.</td></tr></tbody></table>

## Use cases

Human In the Lead fits the following scenarios:

- **Hold a tool by name.** Hold every call to a tool such as `refund_order` until an approver decides.
- **Hold a call by its arguments.** Hold only the calls whose arguments match a condition, such as an `amount` greater than `1000`.
- **Approve repeated calls for a set time.** Approve the same call for a set time, so the approver isn't asked again.
- **Keep a record of decisions.** Review who decided each call, and whether the approved call ran.

## Before you start

You need the following:

- The Gravitee Gamma console, with Agent Management.
- APIM 4.14 or later, and a gateway that runs MCP proxy reactor 5.1.0 or later.
- An MCP Proxy or MCP Studio that has a plan.

This page uses the following terms:

<table><thead><tr><th width="120">Term</th><th>Meaning</th></tr></thead><tbody><tr><td>MCP Proxy</td><td>A Gravitee API that exposes the tools of an MCP server to agents.</td></tr><tr><td>MCP Studio</td><td>An MCP API that you build in Gravitee from your own tools.</td></tr><tr><td>Plan</td><td>The access rule of an API. It decides how a client authenticates.</td></tr><tr><td>Caller</td><td>The application or client that makes the call. Each approval belongs to one caller.</td></tr><tr><td>Approver</td><td>A person or group you name in a rule. Only approvers can approve or reject its calls.</td></tr></tbody></table>

## Next steps

- [Create approval rules](create-approval-rules.md)
- [Require human approval for MCP tool calls](../govern/require-human-approval-for-mcp-tool-calls.md)
- [Decide on held tool calls](decide-on-held-tool-calls.md)
- [Set up approval notifications](set-up-approval-notifications.md)
- [Review the decision history](review-the-decision-history.md)
