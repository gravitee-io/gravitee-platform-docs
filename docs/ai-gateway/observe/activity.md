---
hidden: true
noIndex: true
description: See every model and tool call in AI Gateway, who made it, which model answered, and how it ended, and filter the list to find out why a request failed.
---

# Review activity

The **Activity** page lists calls to models and tools: who made each one, what they asked for, what answered, and how it ended. Use it to confirm that an app is connected, or to determine why a request failed.

<figure><img src="../.gitbook/assets/activity.png" alt="Activity page with a chart of requests over time and a table of two successful calls."><figcaption>The page charts requests over time and lists each call.</figcaption></figure>

## Overview

Use this page when you confirm that an app is connected, or investigate a failed request. It lists individual calls and shows how each one ended. To see what a guardrail or routing strategy did to a call, see [Review decisions](decisions.md). To follow the steps of one call, see [Review traces](traces.md). For trends instead of single calls, see [View dashboards](dashboards.md).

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
            <td>The model that the app requested. For a call to a tool, it can show the tool method.</td>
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
            <td>A code for what went wrong.</td>
        </tr>
        <tr>
            <td><strong>Response Time</strong></td>
            <td>How long the call took.</td>
        </tr>
    </tbody>
</table>

To add columns such as the method, URI, or transaction ID, click **View**.

## Find a call

1. Click **Observability**.
2. Click **Activity**.
3. Select a time range. The default is **Last 5 minutes**. The choices run from **Last 5 minutes** to **Last 365 days**, plus the current and previous week, month, and quarter.
4. To narrow the list, click **Add filter**.
5. Choose what to filter by, such as **Caller**, **LLM Model**, **MCP Tool**, or **Status Code**.
6. Choose an operator.
7. Enter a value.
8. Click **Apply**.
9. Click a row to see the details of the request and the response.

If a call's body wasn't captured, its details say **No body captured**.

**Live** is on by default. While it is on, the list refreshes every minute. Click **Live** to pause it.

## Verification

To verify that Activity records your calls, follow these steps:

1. Send a request from your app.
2. Click **Observability**.
3. Click **Activity**.
4. Check that the request appears in the list after a short delay.

## If a call is missing

Check the following causes:

* The time range is too short. Select a longer one.
* AI Gateway refused the call before it let the caller in. Calls with a wrong, disabled, or expired key, or from a caller with no access group, aren't listed. Check the status and message that your app received. See [API keys](../control/api-keys.md#send-the-key).
* A filter hides it. Remove your filters.

## Next steps

Continue with the following task:

* [Review usage](../spend/usage.md)
