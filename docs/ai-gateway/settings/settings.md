---
description: >-
  Change the AI Gateway path, refresh the model catalog, set provider timeouts
  and key lifetimes, and turn tracing and logging on or off, from one page of
  settings.
noIndex: false
---

# Configure AI Gateway settings

## Overview

Use this page when you set up AI Gateway or change how it reaches providers. The **Settings** page holds the options that you set once: the path prefix, the model catalog, provider timeouts, key lifetime, tracing, and logging. To see the traces that tracing produces, see [Review traces](../observe/traces.md). To add the providers themselves, see [Connect models](../connect/connected-models.md).

<figure><img src="../.gitbook/assets/settings.png" alt="Settings page with the path prefix, model catalog, updates, and provider timeouts."><figcaption><p>The page groups the settings that you set once.</p></figcaption></figure>

All settings share one **Save** bar. Changes apply when you save. To drop your changes, click **Discard**.

## Path prefix

The path prefix is the start of both addresses that your apps call. For the prefix `ai`, they are `/ai/llm` for models and `/ai/mcp` for tools.

The path prefix locks when you add a connection or an MCP server, because apps use it. To change it, first remove all connections and MCP servers. Use lowercase letters, digits, and single dashes. The field previews both addresses as you type.

## Model catalog

The catalog is where model names, limits, and prices come from. When you add a model from the catalog, AI Gateway copies those details. The catalog has the following options:

* **Keep catalog models up to date**. When enabled, AI Gateway updates the limits and prices of models that you added from the catalog at startup and whenever the catalog changes. Values that you changed stay as they are. When disabled, your models stay the same until you refresh them.
* **Refresh now**. This option updates your catalog models immediately. AI Gateway shows **What this refresh changed**: how many models were **Updated**, **Unchanged**, and **Deprecated**, and how many are **New to add from a connection**.

A model that the catalog removes stays in AI Gateway and is marked as deprecated. New models in the catalog aren't added to your AI Gateway for you. Add them from a connection. Models that you added by hand never change.

The **Source** card is read-only. It shows whether the registry was read or a bundled copy is in use. It also shows the source, when the catalog was fetched, read, and changed, and how many models and providers it holds. An administrator sets the source for the installation.

## Provider timeouts

These limits apply to every provider connection. Leave a field empty to keep the default. The following table lists the provider timeouts:

<table><thead><tr><th width="240">Setting</th><th>What it limits</th></tr></thead><tbody><tr><td><strong>Read timeout</strong></td><td>The longest a provider can go without sending anything. A long prompt answered without streaming sends nothing until it's done. The default is 10 seconds.</td></tr><tr><td><strong>Connect timeout</strong></td><td>The longest that opening a connection to a provider can take. The default is 3 seconds.</td></tr><tr><td><strong>Idle timeout</strong></td><td>How long an unused connection stays open. The default is 0, which never closes it.</td></tr><tr><td><strong>Connections per provider</strong></td><td>How many connections AI Gateway opens to each provider. Calls beyond that wait for a free connection. The default is 20.</td></tr></tbody></table>

Enter a number above zero. The timeouts are in seconds. The longest timeout is one hour. When you save a timeout and a provider connection exists, AI Gateway redeploys the LLM proxy.

## Key lifetime

Every new access key expires. The following settings are in days, from 1 to 3650:

* **Default expiry**. This is what a key gets when its creator picks no day.
* **Maximum lifetime**. This is the latest that any key may expire, counted from when it is set.
* **Extend keys in place**. When off, a key's end only moves earlier, and extending a key gives it a new secret. When on, a key's end can move later, within the maximum from the day it is changed, and the secret stays.

Keys that you made before this policy keep their expiry until you replace their secret. See [API keys](../control/api-keys.md).

## Tracing

Tracing records each step of a call, so that you can follow a slow or failed one. Turn on **Trace AI Gateway's calls** to trace both models and tools. The setting applies once their APIs are redeployed. Turning it off stops new traces, and the traces already recorded stay. To see the traces, click **Open traces**. See [Traces](../observe/traces.md).

## Logging

Logging saves the headers and payloads of calls to models and tools, so that you can inspect what an app sent and what came back. It is off by default. The following switches are on the **Logging** card:

* **Log headers**. Saves the headers of each call.
* **Log payloads**. Saves the full prompts, completions, and tool calls.

<figure><img src="../.gitbook/assets/settings-logging.png" alt="Logging card with the Log headers and Log payloads switches, both off, and a View activity button."><figcaption><p>The Logging card has one switch for headers and one for payloads.</p></figcaption></figure>

Each switch covers both requests and responses, and applies to both models and tools. AI Gateway logs a call as your app sent it and as AI Gateway answered it. It doesn't log the provider's side. When you save, AI Gateway redeploys both APIs for you, and logging starts once the redeploy is done. Turning a switch off stops new logging, and the logs already recorded stay.

To see the logged calls, click **View activity**. See [Activity](../observe/activity.md).

{% hint style="warning" %}
Payloads aren't masked. A logged prompt or answer can contain personal data, and anyone who can open **Activity** can read it. Turn on **Log payloads** only when you need it.
{% endhint %}

### Masked credentials

AI Gateway masks the following credentials in the logged headers, whatever the switches say:

<table><thead><tr><th width="320">Header</th><th>What the log shows</th></tr></thead><tbody><tr><td><strong>Authorization</strong>, <strong>Proxy-Authorization</strong></td><td>The scheme and a mask, such as <code>Bearer aih_****</code> for an AI Gateway key, or <code>Bearer ****</code> for a token.</td></tr><tr><td><strong>x-api-key</strong>, <strong>X-Gravitee-Api-Key</strong>, <strong>api-key</strong>, <strong>x-goog-api-key</strong>, <strong>X-Amz-Security-Token</strong></td><td><code>aih_****</code> for an AI Gateway key, otherwise <code>****</code>.</td></tr><tr><td><strong>Cookie</strong>, and <strong>Set-Cookie</strong> in a response</td><td><code>****</code></td></tr></tbody></table>

AI Gateway doesn't mask a call that it refuses before it checks the caller, such as one that an organization flow stops.

## Change a setting

1. Click **Settings**.
2. Change the settings that you want.
3. Click **Save**.

{% hint style="info" %}
If a setting isn't saved, check the following causes:

* **Use lower-case letters, digits and single dashes.** The path prefix isn't valid.
* **Enter a number above zero, or leave it empty.** A timeout or the connection limit isn't valid. A timeout can be up to one hour.
* The path prefix is locked. You can change it only while you have no connection and no MCP server.

If one change fails, the changes after it aren't saved. Fix the field and save again.
{% endhint %}

## Verification

To verify that your settings are saved, follow these steps:

1. Click **Save**.
2. Check that AI Gateway shows **Settings saved**. If a timeout changed and a provider connection exists, the message adds that the LLM proxy is redeployed.

## Next steps

Continue with one of the following tasks:

* [Connect a model provider](../connect/connected-models.md)
* [Review traces](../observe/traces.md)
* [Review activity](../observe/activity.md)
