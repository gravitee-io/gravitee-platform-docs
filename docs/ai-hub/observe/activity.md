---
hidden: true
noIndex: true
description: See every model and tool call in AI Hub, who made it, which model answered, and how it ended, and filter the list to find out why a request failed.
---

# Review activity

The **Activity** page lists calls to models and tools: who made each one, what they asked for, what answered, and how it ended. Use it to confirm that an app is connected, or to determine why a request failed.

<figure><img src="../.gitbook/assets/activity.png" alt="Activity page with a chart of requests over time and a table of two successful calls."><figcaption>The page charts requests over time and lists each call.</figcaption></figure>

## Overview

* **Outcome.** You find individual calls and see how each one ended.
* **Use this when.** You confirm that an app is connected, or investigate a failed request.
* **Not covered here.** For related tasks, see [Review decisions](decisions.md "mention"), [Review traces](traces.md "mention"), and [View dashboards](dashboards.md "mention").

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
            <td>When the call was made.</td>
        </tr>
        <tr>
            <td><strong>Who</strong></td>
            <td>The user or agent that made the call.</td>
        </tr>
        <tr>
            <td><strong>Asked for</strong></td>
            <td>The model or tool that the app requested.</td>
        </tr>
        <tr>
            <td><strong>Answered by</strong></td>
            <td>The model that answered.</td>
        </tr>
        <tr>
            <td><strong>Status</strong></td>
            <td>The HTTP status of the response.</td>
        </tr>
        <tr>
            <td><strong>Error</strong></td>
            <td>A code for what went wrong, such as <code>AIHUB_MODEL_FORBIDDEN</code>.</td>
        </tr>
        <tr>
            <td><strong>Response Time</strong></td>
            <td>How long the call took.</td>
        </tr>
    </tbody>
</table>

To add columns such as the method, URI, or request ID, click **View**.

## Find a call

1. Click **Activity**.
2. Select a time range. The default is **Last 5 minutes**.
3. To narrow the list, click **Add filter**.
4. Choose what to filter by, such as **Caller**, **LLM Model**, **MCP Tool**, or **Status Code**.
5. Choose an operator.
6. Enter a value.
7. Click **Apply**.
8. Click a row to see the details of the request and the response.

AI Hub doesn't record prompts or responses by default, so a call's details can show no body.

While **Live** is on, the list refreshes every minute.

## Verification

To verify that Activity records your calls, follow these steps:

1. Send a request from your app.
2. Click **Activity**.
3. Check that the request appears in the list after a short delay.

## If a call is missing

Check the following causes:

* The time range is too short. Select a longer one.
* AI Hub refused the call before it let the caller in. Calls with a wrong, disabled, or expired key, or from a caller with no access group, aren't listed. Check the status and message that your app received. See [API keys](../control-access/api-keys.md#if-a-request-is-refused "mention").
* A filter hides it. Remove your filters.

## Next steps

* [Review usage](../manage-spend/usage.md "mention")
