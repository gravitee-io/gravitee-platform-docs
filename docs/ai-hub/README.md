---
hidden: true
noIndex: true
description: AI Hub is a hosted AI gateway that puts your model providers behind one endpoint, with a key and a budget for each caller. Learn how it works.
---

# What is AI Hub

## Overview

AI Hub is an AI gateway that Gravitee hosts for you. It puts your model providers, such as OpenAI, Anthropic, and Mistral, behind one OpenAI-compatible endpoint. Each person and agent calls that endpoint with their own API key, which lets you control who spends what.

There's nothing to install. You sign up and bring your own provider API key.

## What AI Hub does

AI Hub provides the following features:

* **Connect your model providers.** Add a provider API key once. The people and agents who call AI Hub never see it.
* **Give each caller their own key.** Create API keys for people and agents.
* **Set budgets.** Limit what your account or an individual key spends. AI Hub refuses a request when a budget that applies to it is used up.
* **See what each call costs.** Review requests with their tokens and cost.
* **Apply guardrails.** Check prompts and responses before they go further.
* **Connect tool servers.** Put your Model Context Protocol (MCP) servers behind one MCP endpoint.

## When to use AI Hub

AI Hub suits the following situations:

* **You want to see what your coding agents cost.** Route Claude Code, Cursor, or Codex through AI Hub to see each request with its tokens and cost.
* **You want each person and agent to have a key and a budget.** Revoke one key without affecting the others, and cap what each key spends.
* **You want to keep provider keys out of your apps.** Your provider API key stays in AI Hub, and callers use AI Hub keys.
* **You use more than one model provider.** Your apps change only the base URL, the API key, and the model name. A virtual model gives an app a backup when a model fails.
* **You want to check what goes to a model.** Guardrails block or redact content, such as personal data, before it reaches the model.
* **You want one place for your tool servers.** AI Hub serves the tools of all your MCP servers from one MCP endpoint.

## What AI Hub supports

The following table lists what AI Hub supports:

<table>
    <thead>
        <tr>
            <th width="220">Area</th>
            <th>Support</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Model providers</td>
            <td>OpenAI, Anthropic, Mistral AI, Google Gemini, DeepSeek, Groq, xAI, Together AI, Fireworks AI, and Azure OpenAI. You can also connect any endpoint that is OpenAI-compatible.</td>
        </tr>
        <tr>
            <td>Request paths</td>
            <td><code>/chat/completions</code>, <code>/responses</code>, and <code>/messages</code>.</td>
        </tr>
        <tr>
            <td>Apps with a guide</td>
            <td>Claude Code, Cursor, and Codex. Any app or SDK that uses an OpenAI-compatible endpoint also works, such as the OpenAI SDK for Python and JavaScript.</td>
        </tr>
        <tr>
            <td>Tool servers</td>
            <td>Remote MCP servers that support Streamable HTTP and have a public HTTPS address.</td>
        </tr>
        <tr>
            <td>Caller authentication</td>
            <td>An AI Hub API key, sent in the <code>Authorization</code>, <code>x-api-key</code>, or <code>X-Gravitee-Api-Key</code> header.</td>
        </tr>
    </tbody>
</table>

## How a request works

A request follows these steps:

1. Your app or coding agent sends a request to AI Hub with its AI Hub API key.
2. AI Hub identifies the caller and checks the budgets that apply.
3. AI Hub forwards the request to the model provider with your provider API key.
4. The response returns to the caller, and AI Hub records the tokens and cost.

## Key concepts

The following table defines the key concepts in AI Hub:

<table>
    <thead>
        <tr>
            <th width="180">Concept</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Connection</td>
            <td>Your account at a model provider, including its API key.</td>
        </tr>
        <tr>
            <td>Model</td>
            <td>A model that a connection offers, under the name that callers use.</td>
        </tr>
        <tr>
            <td>Virtual model</td>
            <td>One name that stands for an ordered list of models.</td>
        </tr>
        <tr>
            <td>User or agent</td>
            <td>Whoever calls AI Hub.</td>
        </tr>
        <tr>
            <td>API key</td>
            <td>The secret a caller uses to call AI Hub. It isn't your provider API key.</td>
        </tr>
        <tr>
            <td>Budget</td>
            <td>A spending limit in dollars over a period of time.</td>
        </tr>
        <tr>
            <td>Guardrail</td>
            <td>A check that runs on a prompt or a response.</td>
        </tr>
    </tbody>
</table>

## Next steps

* [Send your first request](get-started/quickstart.md)
* [Connect an app](connect/connect-an-app.md)
* [Set a budget](manage-spend/budgets.md)
