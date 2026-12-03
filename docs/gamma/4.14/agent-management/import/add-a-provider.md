---
hidden: false
noIndex: false
description: Add a provider to connect Agent Management to an LLM service with a credential. Follow the steps to add a custom, known, or Azure AI Foundry provider.
---

# Add a provider

A provider connects Agent Management to an LLM service. You add a provider in a three-step wizard: you name it, describe the connection and choose the credential it uses, and then add its models.

## Provider types

The first step of the wizard offers the following provider types:

* **Custom provider**. Any endpoint that speaks a supported protocol.
* **Azure AI Foundry**. One Azure AI Foundry account, with the models it deploys.
* **Known providers**. Anthropic, DeepSeek, Fireworks AI, Google Gemini, Groq, Mistral AI, OpenAI, Together AI, and xAI.

A known provider fills in its protocol, base URL, and authentication for you. A custom provider takes any endpoint that speaks a supported protocol.

## Prerequisites

Before you add a provider, ensure you have a credential for the service, or the secret to create one. The wizard can create a credential for you.

## Add a custom or known provider

To add a custom or known provider, complete the following steps:

1. In the Gamma console, open **Agent Management**.
2. Under **Connect**, click **Providers**.

    <figure><img src="../.gitbook/assets/gamma-aim-providers-list.png" alt="The Providers page, with the Add provider button, and a list showing the Name, Type, Protocol, Base URL, Credential, and Models of one provider"><figcaption><p>The <strong>Providers</strong> page, with one provider in the list</p></figcaption></figure>

3. Click **Add provider**.
4. On the **Provider details** step, select the **Provider type**, and then enter a **Name**. The **Slug** is generated from the name, names the models of the provider, and can't change after you create the provider.
5. Click **Next**.
6. On the **Connection** step, check or enter the **Protocol** and the **Base URL**. For a known provider, both are filled in.
7. In **Authentication**, select **No authentication**, **API key**, or **Bearer token**.
8. In **Credential**, select a credential. To create one, click **Create new credential**.
9. Optionally, click **Add header** to add a custom header that Gravitee sends with every call to this provider.
10. Click **Next**.
11. On the **Models** step, add the models of the provider. See [Add the models](#add-the-models).
12. Click **Create provider**.

You can create the provider without models and add them later.

### Choose the protocol and authentication

The protocol decides which authentication options the provider offers. The following table lists them:

| Protocol | Authentication options |
| --- | --- |
| **OpenAI-compatible** | **No authentication**, **API key**, **Bearer token** |
| **OpenAI** | **No authentication**, **API key**, **Bearer token** |
| **Anthropic** | **No authentication**, **API key** |
| **Gemini** | **No authentication**, **API key** |

Only a custom provider can use **No authentication**. A known provider needs a credential.

### Choose or create a credential

The **Credential** list shows the credentials that match the authentication you selected. When none matches, the step says that no credential of that type exists in the environment.

To create a credential without leaving the wizard, complete the following steps:

1. Click **Create new credential**.
2. In the credential dialog, enter a **Name**.
3. Under **Secret**, select **Store a value** or **Reference a secret**.
4. Enter the value, or the reference to a secret that already exists.
5. Click **Create credential**.

Gravitee selects the new credential for you. The provider only references the credential, so when you rotate the credential, the provider picks up the change. For credentials in general, see [Manage credentials](../../platform-management/manage-credentials.md).

### Add the models

For every provider type, you can click **Add models** and enter each model by hand. See [Add models by hand](manage-provider-models.md#add-models-by-hand).

The step also lists models you can select, depending on the provider type:

* **Known provider**. The step lists the models of the provider with their name, upstream model ID, and price. Select the models you want.
* **Azure AI Foundry**. The step lists the deployments of the Azure account. Select the deployments you want.

## Add an Azure AI Foundry provider

When you select **Azure AI Foundry**, the **Connection** step has the following sections:

* **Azure account**. Enter the **Subscription ID**, **Resource group**, and **Account name**, and optionally the **Inference endpoint** and the **API version**.
* **Runtime**. Choose the **Runtime credential** that the Gateway calls Azure with.
* **Discovery**. Choose the **Discovery credential**, or paste an **Azure bearer token**. Gravitee uses the token to list the deployments once, and doesn't store it.

On the **Models** step, the wizard lists the deployments of the account with the discovery credential or the token. See [Add the models](#add-the-models).

## Verification

To verify the provider works as expected, follow these steps:

1. Check that `Added <provider name>` is shown after you click **Create provider**.
2. On the **Providers** page, check that the provider shows the **Type**, **Protocol**, **Base URL**, **Credential**, and number of **Models** you set.
3. Open the provider and check that **Credential used** shows the credential and its authentication.
