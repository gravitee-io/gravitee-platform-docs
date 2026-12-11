---
hidden: true
noIndex: true
description: Follow each step of an AI Gateway call, from its checks to the model provider or tool server and back, to find out where a slow or failed call spent its time.
---

# Review traces

A trace shows the steps of one call, in order, from AI Gateway's own checks to the model provider or tool server and back. Use traces to find where a slow or failed call spent its time.

## Overview

Use this page when you want to find where a slow or failed call spent its time. A trace shows the steps of one call, in order. To find the call first, see [Review activity](activity.md). For trends across many calls, see [View dashboards](dashboards.md).

## Prerequisites

Before you begin, ensure you have the following:

* Tracing is on. It's on by default.

## Turn tracing on or off

1. Click **Settings**.
2. In the **Tracing** section, turn on **Trace AI Gateway's calls**.
3. Click **Save**.

The setting applies to both models and tools, once their APIs are redeployed. If you turn it off, AI Gateway stops recording new traces. The traces already recorded stay. If tracing is off, the **Traces** page says `Tracing is off: new calls leave no trace.`

## Find a trace

1. Click **Observability**.
2. Click **Traces**.
3. In the **API** field, select **LLM proxy** for calls to models. For calls to tools, select **Tools**. **Tools** appears once you add an MCP server.
4. Select a time range. The default is **Last 5 minutes**.
5. To narrow the list, click **Add filter**.
6. Click a trace to see its steps.

The list shows the start time, status, service, operation, and duration of each trace.

To change the setting from this page, click **Tracing settings**.

## Verification

To verify that tracing works, follow these steps:

1. Send a request.
2. Click **Observability**.
3. Click **Traces**.
4. In the **API** field, select **LLM proxy**.
5. Check that the call appears in the list.

## If no traces appear

Check the following causes:

* **No traces found** means that there are none for this API in the time range. Select a longer range.
* Tracing is off. Turn it on in **Settings**.
* You changed the setting recently. It applies after the APIs are redeployed, so new calls can take a moment.

To find a call without traces, use the [Activity](activity.md) page.

## Next steps

Continue with one of the following tasks:

* [See individual calls](activity.md)
* [Review dashboards](dashboards.md)
