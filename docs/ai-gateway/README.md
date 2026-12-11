---
hidden: true
noIndex: true
description: AI Gateway is a hosted service that puts your model providers behind one endpoint, with a key and a budget for each caller. Learn how it works.
---

# What is AI Gateway

## Overview

AI Gateway is a service that Gravitee hosts for you. Your apps and coding agents call one OpenAI-compatible endpoint, and AI Gateway sends each request on to your model providers, such as OpenAI, Anthropic, and Mistral. Your provider API keys stay in AI Gateway.

Each person and agent calls with their own API key, which lets you control who spends what. Access groups decide which models and tools each caller gets, and budgets limit what AI Gateway as a whole, a team, a person or agent, or a key spends. Guardrails check prompts and responses. One MCP endpoint serves the tools of your Model Context Protocol (MCP) servers.

There's nothing to install. You sign up and bring your own provider API key.

## What AI Gateway does

AI Gateway provides the following features:

* **Connect your model providers.** Add a provider API key once. The people and agents who call AI Gateway never see it.
* **Give each caller their own key.** Create API keys for people and agents.
* **Control access.** Give users, agents, and teams the models and tools that they need with access groups. AI Gateway refuses everything else.
* **Set budgets.** Limit what your account, a team, a person or agent, or an individual key spends. AI Gateway refuses a request when a budget that applies to it is used up.
* **See what is spent.** Review spend by team, person, key, and provider, and follow tokens and cost over time on dashboards.
* **Apply guardrails.** Check prompts and responses before they go further.
* **Connect tool servers.** Put your MCP servers behind one MCP endpoint.
* **Try it in the console.** Chat with your models in the Playground, as the user or agent that a key belongs to, and see what AI Gateway did with each call.

## When to use AI Gateway

AI Gateway suits the following situations:

* **You want to see what your coding agents cost.** Route Claude Code, Cursor, or Codex through AI Gateway to see what each caller spends.
* **You want each person and agent to have a key and a budget.** Revoke one key without affecting the others, and cap what each key spends.
* **You want to keep provider keys out of your apps.** Your provider API key stays in AI Gateway, and callers use AI Gateway keys.
* **You use more than one model provider.** Your apps change only the base URL, the API key, and the model name. A virtual model gives an app a backup when a model fails.
* **You want to check what goes to a model.** Guardrails block or redact content, such as personal data, before it reaches the model.
* **You want one place for your tool servers.** AI Gateway serves the tools of all your MCP servers from one MCP endpoint.

## What AI Gateway supports

The following table lists what AI Gateway supports:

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
            <td><code>/chat/completions</code>, <code>/responses</code>, and <code>/messages</code>. The <code>/models</code> path lists the models that a caller can use.</td>
        </tr>
        <tr>
            <td>Apps with a guide</td>
            <td>Claude Code, Cursor, and Codex. Any app or SDK that uses an OpenAI-compatible endpoint also works, such as the OpenAI SDK for Python and JavaScript.</td>
        </tr>
        <tr>
            <td>Tool servers</td>
            <td>Remote MCP servers that support Streamable HTTP.</td>
        </tr>
        <tr>
            <td>Caller authentication</td>
            <td>An AI Gateway API key, sent in the <code>Authorization</code>, <code>x-api-key</code>, or <code>X-Gravitee-Api-Key</code> header.</td>
        </tr>
    </tbody>
</table>

## How a request works

A request follows these steps:

1. Your app or coding agent sends a request to AI Gateway with its AI Gateway API key.
2. AI Gateway identifies the caller, checks what their access groups give them, and checks the budgets that apply.
3. AI Gateway forwards the request to the model provider with your provider API key.
4. The response returns to the caller, and AI Gateway records the tokens and cost.

## Key concepts

The following table defines the key concepts in AI Gateway:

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
            <td>Whoever calls AI Gateway.</td>
        </tr>
        <tr>
            <td>Access group</td>
            <td>A list of models and tools that you give to users, agents, and teams.</td>
        </tr>
        <tr>
            <td>API key</td>
            <td>The secret a caller uses to call AI Gateway. It isn't your provider API key.</td>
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
* [Try models in the Playground](test/playground.md)
* [Connect an app](get-started/connect-an-app.md)
* [Set a budget](spend/budgets.md)
