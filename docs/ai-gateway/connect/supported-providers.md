---
description: >-
  See which model providers you can connect to AI Gateway, how AI Gateway sends
  your key to each one, and where each provider's models come from.
noIndex: true
---

# Supported model providers

AI Gateway connects to the model providers in the following table. A connection is your account at a provider. Each connection offers the models that you choose, and your apps call them by name.

This page lists the providers and where their models come from. To add a connection, see [Manage connected models](connected-models.md).

## Supported providers

<table><thead><tr><th width="180">Provider</th><th width="240">How AI Gateway sends your key</th><th>Where the models come from</th></tr></thead><tbody><tr><td>OpenAI</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>Anthropic</td><td>In the <code>x-api-key</code> header</td><td>The model catalog</td></tr><tr><td>Amazon Bedrock</td><td>As a Bearer token</td><td>The models that Amazon Bedrock lists for your AWS region</td></tr><tr><td>Azure OpenAI</td><td>In the <code>api-key</code> header</td><td>None. You enter your Azure deployment names.</td></tr><tr><td>Google Gemini</td><td>In the <code>x-goog-api-key</code> header</td><td>The model catalog</td></tr><tr><td>Mistral AI</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>DeepSeek</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>Groq</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>xAI</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>Together AI</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>Fireworks AI</td><td>As a Bearer token</td><td>The model catalog</td></tr><tr><td>Other</td><td>As you choose</td><td>None. You add the models yourself.</td></tr></tbody></table>

## Where models come from

### Providers with a model catalog

For OpenAI, Anthropic, Google Gemini, Mistral AI, DeepSeek, Groq, xAI, Together AI, and Fireworks AI, AI Gateway has a model catalog. You select which of the catalog's models the connection offers, and AI Gateway fills in each model's price, limits, and capabilities.

The catalog is a curated list, not every model that a provider has. To add a model that the catalog doesn't list, see [Add or remove models](connected-models.md#add-or-remove-models).

### Amazon Bedrock

No catalog lists Amazon Bedrock's models. When you test your Amazon Bedrock API key in an AWS region, AI Gateway asks Amazon Bedrock which models it offers there. The list can include models that your AWS account doesn't have access to.

AI Gateway doesn't support the AWS China regions.

Amazon Bedrock model IDs can hold a colon, which callers can't send. By default, callers use the model ID without the version after the colon. For example, callers use `eu.amazon.nova-micro-v1` for the model `eu.amazon.nova-micro-v1:0`. You can change the name that callers use.

### Azure OpenAI

Azure has no model list. Enter the name of your Azure deployment as the model. Callers use the same name, unless you change it.

For the **Resource URL**, enter the address that your Azure resource shows under **Keys and Endpoint**, such as `https://my-resource.openai.azure.com`. AI Gateway calls the OpenAI-compatible address of that resource, which ends in `/openai/v1`.

## Connect your own endpoint

To connect a provider that isn't in the list, select **Other**. Use it for a private or self-hosted model server, or any service with a compatible API.

Enter the **URL** of the endpoint, which is the part before `/chat/completions`. Under **Advanced**, set the following options:

<table><thead><tr><th width="220">Option</th><th>Description</th></tr></thead><tbody><tr><td><strong>Request format</strong></td><td>The API that the endpoint speaks: <strong>OpenAI compatible</strong>, <strong>OpenAI</strong>, <strong>Anthropic</strong>, or <strong>Amazon Bedrock</strong>. The default is <strong>OpenAI compatible</strong>.</td></tr><tr><td><strong>How the key is sent</strong></td><td><strong>Bearer token</strong>, or <strong>In a header of its own</strong>. For a header of its own, enter the header's name.</td></tr></tbody></table>

AI Gateway has no model list for your own endpoint, so add each model yourself.

{% hint style="info" %}
**Other** doesn't offer Google Gemini or Vertex AI as a request format. To use Gemini, connect **Google Gemini** from the provider list.
{% endhint %}

## Next steps

Continue with one of the following tasks:

* [Manage connected models](connected-models.md)
* [Manage virtual models](virtual-models.md)
