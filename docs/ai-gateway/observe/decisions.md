---
hidden: true
noIndex: true
description: See what AI Gateway guardrails and routing strategies did to your calls, such as blocking, redacting, or rerouting them, and why, without storing any message.
---

# Review decisions

The **Decisions** page lists what [guardrails](../guardrails/guardrails.md) and [routing strategies](../routing/routing-strategies.md) did to your calls, and why. It never stores the messages themselves.

<figure><img src="../.gitbook/assets/decisions.png" alt="Decisions page with a blocked call and a rerouted call, and the reason for each."><figcaption>Each row shows what AI Gateway did to a call and why.</figcaption></figure>

## Overview

* **Outcome.** You see what guardrails and routing strategies did to your calls, and why.
* **Use this when.** You want to know why a call was blocked or sent to another model.
* **Not covered here.** For related tasks, see [Review activity](activity.md) and [Manage guardrails](../guardrails/guardrails.md).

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

1. Click **Observability**.
2. Click **Decisions**.
3. Select a time range. The default is **Last 24 hours**. The other choices are **Last hour** and **Last 7 days**.
4. To narrow the list, search by request ID, or use the **Decided by** and **What it did** filters. **What it did** offers **Blocked**, **Redacted**, **Error**, **Let through**, and **Any routing decision**.
5. Click the arrow at the end of a row to see everything that was decided on the same call.

By default, the list hides calls that a guardrail let through. To show them, turn on **Calls left as they were**. Routing decisions that only kept a conversation's model for its tool loop are hidden too. To show them, turn on **Tool-loop calls**. A strategy that only observed is shown in grey.

A search by request ID ignores both switches and the time range, and finds everything that was decided on its call. Guardrail decisions go back a week.

Each guardrail and each routing strategy also has a **Decisions** tab that lists only its own decisions.

## Verification

To verify that Decisions records a guardrail, follow these steps:

1. Send a request that a deployed guardrail blocks.
2. Click **Observability**.
3. Click **Decisions**.
4. Check that the call appears as **Blocked**, with the name of the check that matched.
5. To find the same call, search for its request ID on the [Activity](activity.md) page.

## If a decision is missing

Check the following causes:

* A guardrail let the call through. Turn on **Calls left as they were**.
* A strategy kept the model for a tool loop. Turn on **Tool-loop calls**.
* The time range is too short. Select a longer one, or search by request ID.
* The guardrail or strategy isn't deployed or active.
* You can't see one kind of decision. A message tells you when guardrail decisions or routing decisions aren't shown.
* To find a call that AI Gateway refused, check the [Activity](activity.md) page.

## Next steps

Continue with one of the following tasks:

* [Create a guardrail](../guardrails/guardrails.md)
* [Create a routing strategy](../routing/routing-strategies.md)
