---
hidden: true
noIndex: true
description: See what AI Hub guardrails and routing strategies did to your calls, such as blocking, redacting, or rerouting them, and why, without storing any message.
---

# Review decisions

The **Decisions** page lists what [guardrails](../control-requests/guardrails.md "mention") and [routing strategies](../control-requests/routing-strategies.md "mention") did to your calls, and why. It never stores the messages themselves.

<figure><img src="../.gitbook/assets/decisions.png" alt="Decisions page with a blocked call and a rerouted call, and the reason for each."><figcaption>Each row shows what AI Hub did to a call and why.</figcaption></figure>

## Overview

* **Outcome.** You see what guardrails and routing strategies did to your calls, and why.
* **Use this when.** You want to know why a call was blocked or sent to another model.
* **Not covered here.** For related tasks, see [Review activity](activity.md "mention") and [Manage guardrails](../control-requests/guardrails.md "mention").

## What each row shows

The following table describes the details that each row shows:

<table>
    <thead>
        <tr>
            <th width="200">Column</th>
            <th>What it shows</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Time</strong></td>
            <td>When the decision was made.</td>
        </tr>
        <tr>
            <td><strong>Who</strong></td>
            <td>The user or agent that made the call.</td>
        </tr>
        <tr>
            <td><strong>Model</strong></td>
            <td>For a routing decision, the model that was asked for and the model that answered.</td>
        </tr>
        <tr>
            <td><strong>Decided by</strong></td>
            <td>The guardrail or routing strategy.</td>
        </tr>
        <tr>
            <td><strong>What it did</strong></td>
            <td>Blocked, Redacted, Error, Let through, Routed, Refused, or Observed.</td>
        </tr>
        <tr>
            <td><strong>Why</strong></td>
            <td>The check that matched, or the routing reason.</td>
        </tr>
    </tbody>
</table>

## Find a decision

1. Click **Decisions**.
2. Select a time range. The default is **Last 24 hours**.
3. To narrow the list, search by request ID, or use the **Decided by** and **What it did** filters.
4. Click a row to see everything that was decided on the same call.

By default, the list hides calls that a guardrail let through, and calls that a strategy didn't change. To show them, turn on **Calls left as they were**. To show follow-up calls in a tool conversation, turn on **Tool-loop calls**.

Each guardrail also has a **Decisions** tab that lists only its own decisions.

## Verification

To verify that Decisions records a guardrail, follow these steps:

1. Send a request that a deployed guardrail blocks.
2. Click **Decisions**.
3. Check that the call appears as **Blocked**, with the name of the check that matched.
4. To find the same call, search for its request ID on the [Activity](activity.md "mention") page.

## If a decision is missing

Check the following causes:

* The call was let through, or a strategy didn't change it. Turn on **Calls left as they were**.
* The time range is too short. Select a longer one.
* The guardrail or strategy isn't deployed or active.
* A call that AI Hub refused before it let the caller in has no decision. Check the [Activity](activity.md "mention") page for the reason.

## Next steps

* [Create a guardrail](../control-requests/guardrails.md "mention")
* [Create a routing strategy](../control-requests/routing-strategies.md "mention")
