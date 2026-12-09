---
description: Turn on human approval for an MCP Proxy or MCP Studio, and see how a held call waits. Follow the steps to start holding tool calls.
---

# Require human approval for MCP tool calls

Turn on human approval for an MCP Proxy or MCP Studio so that your approval rules can hold its tool calls.

A call is held when an enabled [approval rule](../human-in-the-lead/create-approval-rules.md) matches it and human approval is on for the proxy that serves it.

## Before you start

Make sure these are in place. If one is missing, matching calls are not held.

- **Policy plugin:** the human-approval policy plugin is installed on the Management API. Without it, turning on human approval returns an error.
- **Gateway:** the gateway runs MCP proxy reactor 5.1.0 or later. Earlier versions never check calls.
- **Plan with a subscription:** each approval belongs to one caller, so the proxy's plan must identify the application that calls. Without a subscription, the call is rejected automatically.
  - API key plan: the caller is the application that holds the subscription.
  - OAuth2 plan: turn on **Require subscription** on the plan, and subscribe the application whose client ID is in the token.
  - Keyless plan: it can't identify the caller, so calls that a rule matches are rejected.

## Turn on human approval for an MCP Proxy

Go to **Secure > MCP Proxies**. MCP Studio APIs are listed there too. Open the API, go to **Overview**, and turn on **Enable human approval** in the **Human approval** card.

<figure><img src="../.gitbook/assets/gamma-hitl-human-approval-card.png" alt="The Human approval card with the Enable human approval toggle on"><figcaption><p>The Human approval card of an MCP Proxy</p></figcaption></figure>

## While the call waits

A held call does not fail. The gateway keeps the request open for up to 20 seconds and tells the agent that the call is waiting for approval. What happens next depends on the agent's MCP client.

For example, an agent calls `refund_order` for 500, and a rule holds the call until a finance approver decides:

- **MCP protocol 2026-07-28 or later:** the client retries by itself, and each attempt waits up to 20 seconds. If nobody has decided after 8 attempts, about 160 seconds, the gateway falls back to the retry logic: it tells the agent to call the tool again with the same arguments. The new call starts another cycle.
- **Older clients:** the client can't retry by itself. After each 20-second wait, the agent is told that the call needs human approval and has not run, and to call the tool again with the same arguments.

Once the approver approves, the agent's next attempt runs the call and gets the tool's result.

## If a call is not held

Check these, in order:

- Human approval is on for the proxy that serves the tool.
- The rule is enabled, and its tools and conditions match the call.
- The policy plugin is installed and the gateway runs MCP proxy reactor 5.1.0 or later.
- The plan identifies the caller.
- You saved the rule a few seconds ago. New and changed rules need a few seconds to reach the gateway.

## Turn off human approval

To stop holding calls, switch off **Enable human approval** and select **Switch off**.

## Next steps

- [Decide on held tool calls](../human-in-the-lead/decide-on-held-tool-calls.md)
- [Set up approval notifications](../human-in-the-lead/set-up-approval-notifications.md)
