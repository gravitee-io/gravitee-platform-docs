---
hidden: false
noIndex: false
description: Manage a provider to read its connection, change its credential, or remove it from Agent Management. Follow the steps to edit or remove a provider.
---

# Manage a provider

The **Providers** page lists the providers of an environment with their **Name**, **Type**, **Protocol**, **Base URL**, **Credential**, and number of **Models**. Search by provider name or slug to find one.

## Read a provider

To read a provider, complete the following steps:

1. In the Gamma console, open **Agent Management**.
2. Under **Connect**, click **Providers**.
3. Click the name of the provider.

The provider page has the following parts:

* **Provider information**. The **Slug**, **Type**, **Protocol**, **Base URL**, **Custom headers**, and the dates the provider was created and last updated.
* **Credential used**. The credential the provider authenticates with, its **Authentication**, and its **Expires** date. The provider only references the credential, so a rotation in the credentials of Platform Management applies to the provider. See [Manage credentials](../../platform-management/manage-credentials.md).
* **Models**. The models of the provider. See [Manage provider models](manage-provider-models.md).

## Edit a provider

You can change the name, the connection, the credential, and the custom headers of a provider. The slug names the models of the provider and can't change.

To edit a provider, complete the following steps:

1. On the provider page, in **Provider information**, click **Edit**.
2. Change the **Name**, **Protocol**, **Base URL**, **Authentication**, **Credential**, or custom headers.
3. Click **Save changes**.

You can also open the editor from the actions menu of the provider in the **Providers** list.

## Remove a provider

When you remove a provider, Gravitee removes the provider and its models from the catalog, and you can't undo the removal. The credential the provider references stays in the credentials of Platform Management.

To remove a provider, complete the following steps:

1. On the **Providers** page, click the actions menu of the provider.
2. Click **Remove**.
3. In the **Remove this provider?** dialog, click **Remove provider**.

## Verification

To verify the change worked as expected, follow these steps:

1. After an edit, open the provider and check that **Provider information** and **Credential used** show your changes.
2. After a removal, check that the provider is no longer in the **Providers** list.
