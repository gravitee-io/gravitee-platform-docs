---
hidden: true
noIndex: true
description: Change the AI Hub path, refresh the model catalog, set provider timeouts, and turn tracing on or off, from one page of settings.
---

# Settings

The **Settings** page holds the options that you set once: the path that your apps call, how models stay current, how AI Hub reaches providers, and what it traces.

<figure><img src="../.gitbook/assets/settings.png" alt="Settings page with the path prefix, model catalog, updates, and provider timeouts"><figcaption></figcaption></figure>

All settings share one **Save** bar at the bottom of the page. Changes apply when you save.

## Path prefix

The path prefix is the start of both addresses that your apps call. For the prefix `ai`, they are `/ai/llm` for models and `/ai/mcp` for tools.

The path prefix locks when you add a connection or an MCP server, because apps use it. To change it, you can't have either. Use lowercase letters, digits, and single dashes.

## Model catalog

The catalog is where model names, limits, and prices come from. When you add a model from the catalog, AI Hub copies those details.

* **Keep catalog models up to date**: when on, AI Hub updates the limits and prices of models that you added from the catalog whenever the catalog changes. Values that you changed stay as they are. When off, your models stay the same until you refresh them.
* **Refresh now**: updates your catalog models immediately. AI Hub shows how many models it updated and how many new models you can add.

A model that the catalog removes stays in AI Hub and is marked as deprecated. New models in the catalog aren't added to your hub for you. Add them from a connection. Models that you added by hand never change.

The **Source** card is read-only. It shows where the catalog comes from, when it was last read, and how many models it holds.

## Provider timeouts

These limits apply to every provider connection. Leave a field empty to keep the default.

<table><thead><tr><th width="240">Setting</th><th>What it limits</th></tr></thead><tbody><tr><td><strong>Read timeout</strong></td><td>The longest a provider can go without sending anything. A long prompt answered without streaming sends nothing until it's done. The default is 10 seconds.</td></tr><tr><td><strong>Connect timeout</strong></td><td>The longest that opening a connection to a provider can take. The default is 3 seconds.</td></tr><tr><td><strong>Idle timeout</strong></td><td>How long an unused connection stays open.</td></tr><tr><td><strong>Connections per provider</strong></td><td>How many connections AI Hub opens to each provider. Calls beyond that wait for a free connection. The default is 20.</td></tr></tbody></table>

Enter a number above zero. Saving a timeout redeploys the models endpoint.

## Tracing

Tracing records each step of a call, so that you can follow a slow or failed one. Turn on **Trace AI Hub's calls** to trace both models and tools. To see the traces, click **Open traces**. See [Traces](../observe/traces.md).

## Change a setting

1. Click **Settings**.
2. Change the settings that you want.
3. Click **Save**.

## Verification

AI Hub shows **Settings saved**.

## If a setting isn't saved

* **Use lower-case letters, digits and single dashes**: the path prefix isn't valid.
* **Enter a number above zero, or leave it empty**: a timeout or the connection limit isn't valid. A timeout can be up to one hour.
* The path prefix is locked. You can change it only while you have no connection and no MCP server.

If one change fails, the changes after it aren't saved. Fix the field and save again.

## Next steps

* [Connect a model provider](../add-models/connected-models.md).
* [Review traces](../observe/traces.md).
