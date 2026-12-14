---
description: Turn on human approval for an MCP Proxy or MCP Studio, and see how a held call waits. Follow the steps to start holding tool calls.
---

# Require human approval for MCP tool calls

## Overview

* **Outcome.** Human approval is on for an MCP Proxy or MCP Studio, so that your approval rules can hold its tool calls. A call is held when an enabled approval rule matches it and human approval is on for the proxy that serves it.
* **Use this when.** You have approval rules, and you want them to hold the tool calls of a proxy.
* **Not covered here.** To create the rules, see [Create approval rules](../human-in-the-lead/create-approval-rules.md). To approve or reject a held call, see [Decide on held tool calls](../human-in-the-lead/decide-on-held-tool-calls.md). To notify approvers, see [Set up approval notifications](../human-in-the-lead/set-up-approval-notifications.md).

## Prerequisites

Before you begin, ensure you have met the following requirements:

- **License.** Your license includes Human In the Lead. Without it, human approval can be switched off but not on.
- **Permissions.** You have the permission to update the API and the permission to update approval rules. Without them, the **Enable human approval** switch is disabled.
- **Policy plugin.** The human-approval policy plugin is installed on the Management API. Without it, enabling human approval returns an error.
- **Gateway.** The gateway runs MCP proxy reactor 5.1.0 or later. Earlier versions never check calls.
- **Plan with a subscription.** Each approval belongs to one caller, so the proxy's plan must identify the application that calls. Without a subscription, the call is rejected automatically.
  - API key plan. The caller is the application that holds the subscription.
  - OAuth2 plan. Turn on **Require subscription** on the plan, and subscribe the application whose client ID is in the token.
  - Keyless plan. It can't identify the caller, so calls that a rule matches are rejected.

If the policy plugin, gateway, or plan requirement is missing, matching calls are not held.

## Enable human approval for an MCP Proxy

To enable human approval, complete the following steps:

1. Open **Secure**.
2. Click **MCP Proxies**. MCP Studio APIs are listed there too.
3. Open the API.
4. Click **Overview**.
5. In the **Human approval** card, turn on **Enable human approval**.

    <figure><img src="../.gitbook/assets/gamma-hitl-human-approval-card.png" alt="The Human approval card with the Enable human approval toggle on"><figcaption></figcaption></figure>

6. In the **Switch human approval on?** dialog, click **Switch on**.

This saves and deploys the API. If the API has other changes that are not deployed yet, they are deployed too. If Kubernetes or automation manages the API, the change is saved and applies on its next apply.

## Verification

To confirm that the task succeeded, complete the following steps:

1. Check that the **Human approval** card shows **Human approval enabled**.
2. Call a tool that an enabled approval rule matches.
3. Check that the call waits in the Human In the Lead Inbox.

## While the call waits

A held call does not fail. The gateway keeps the request open for up to 20 seconds and tells the agent that the call is waiting for approval. What happens next depends on the agent's MCP client.

For example, an agent calls `refund_order` for 500, and a rule holds the call until a finance approver decides. The following list describes what each kind of client does:

- **MCP protocol 2026-07-28 or later.** The client retries by itself, and each attempt waits up to 20 seconds. If nobody has decided after 8 attempts, about 160 seconds, the gateway falls back to the retry logic. It tells the agent to call the tool again with the same arguments. The new call starts another cycle.
- **Older clients.** The client can't retry by itself. After each 20-second wait, the agent is told that the call needs human approval and has not run, and to call the tool again with the same arguments.

Once the approver approves, the agent's next attempt runs the call and gets the tool's result.

## If a call is not held

Check the following, in order:

- Human approval is on for the proxy that serves the tool.
- The rule is enabled, and its tools and conditions match the call.
- The policy plugin is installed and the gateway runs MCP proxy reactor 5.1.0 or later.
- The plan identifies the caller.
- You saved the rule a few seconds ago. New and changed rules need a few seconds to reach the gateway.
- The deployment succeeded. If the **Human approval** card shows that the deployment failed, the gateway still runs the previous deployment, so click **Deploy again**.

## Disable human approval

To stop holding calls, complete the following steps:

1. In the **Human approval** card, switch off **Enable human approval**.
2. In the **Switch human approval off?** dialog, click **Switch off**.

## Next steps

- [Decide on held tool calls](../human-in-the-lead/decide-on-held-tool-calls.md)
- [Set up approval notifications](../human-in-the-lead/set-up-approval-notifications.md)
