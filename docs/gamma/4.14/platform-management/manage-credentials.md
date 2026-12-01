---
hidden: false
noIndex: false
description: >-
  The Credentials page holds the credentials that modules reuse to call a
  service. Follow the steps to create, edit, and delete a credential.
---

# Manage credentials

The **Credentials** page holds the credentials that modules reuse to call a service, such as the API key of an LLM provider. You create a credential once and reuse it everywhere.

Each environment keeps its own credentials. A credential has a name, a type, and the secret values the type needs. It can also have an expiry date, which is a reminder to replace the credential. The date doesn't stop the credential from being used.

## Credential types

You choose the type when you create the credential, and it can't change afterward. The following table lists each type with its settings and its secret values:

| Type | Settings | Secret values |
| --- | --- | --- |
| **Bearer token** | None | **Token** |
| **API key** | **Header name** | **Value** |
| **OAuth2 client credentials** | **Token URL**, optional **Scopes**, and optional **Audience** | **Client ID**, **Client secret** |
| **Basic auth** | None | **Username**, **Password** |
| **Service account** | None | **Service account key** |

The OAuth2 **Token URL** must be an `https` URL, with no user name or password in it.

## Secret source

For each credential, you choose where the secret values come from. The following options are available:

* **Store a value**. Gravitee keeps the value as a secret. This needs the permission to create secrets.
* **Reference a secret**. Point the credential at a secret that already exists, in Gravitee or in a vault, such as `/vault/secret/data/my-service:key`. A reference to a Gravitee secret has the form `/gravitee/{key}:value?envId={envId}`. See [Manage environment secrets](manage-environment-secrets.md).

To let APIs pick up a rotated value without a redeploy, add `?renewable=true&reloadOnChange=true` to the reference. When the reference already has a query, add `&renewable=true&reloadOnChange=true` instead. Gravitee adds these options itself to the values that it stores. Running APIs pick up the new value on their next secret refresh. With the default Gateway settings, this takes up to 1 day and 15 minutes.

## Prerequisites

Before you manage credentials, ensure your role has the **CREDENTIAL** environment permission. The **Credentials** page is hidden from roles that can't read it. Existing installations grant the permission to the **ADMIN** and **API_PUBLISHER** roles when they upgrade, unless an administrator already set it.

The **SECRET** environment permission controls stored values. By default, only the **ADMIN** role has it. The **API_PUBLISHER** role gets **CREDENTIAL** with every action, but not **SECRET**. Your role needs the following **SECRET** actions:

* **Read**, to reference a Gravitee secret.
* **Create**, to store a value. Without it, the console disables **Store a value**, and you can only reference a secret that already exists.
* **Update**, to replace a stored value.
* **Delete**, to delete a credential that stores its values. Without it, the console hides **Delete** on that credential.

## Create a credential

To create a credential, complete the following steps:

1. Click **Home**, or the name of the product you're working in.
2. Select **Platform Management**.
3. Open the **Environment** section. The section names show when you hover over the section icons.
4. Under **System & Security**, click **Credentials**.
5. Click **Add credential**.
6. In **Credential details**, enter a name, and click **Next**.
7. In **Authentication**, select the **Type**.

    <figure><img src=".gitbook/assets/gamma-platform-add-credential-authentication.png" alt="The Authentication step of the Add credential page, with the credential types, the Store a value and Reference a secret choice, a Token field, and the Expires field"><figcaption><p>The <strong>Authentication</strong> step, with <strong>Bearer token</strong> selected</p></figcaption></figure>

8. Under **Secret source**, select **Store a value** or **Reference a secret**.
9. Enter the type's settings, such as **Header name** for an API key.
10. Enter each secret value or reference.
11. Optionally, set **Expires**.
12. Click **Create credential**.

If a reference to a Gravitee secret doesn't have the form `/gravitee/{key}:value?envId={envId}`, the console refuses it and shows the form it expects.

## Edit a credential

The edit page has three sections: **Credential details**, **Secret**, and **Ownership & expiry**. The type is fixed once the credential exists. To use a different type, create a new credential.

To edit a credential, complete the following steps:

1. On the **Credentials** page, click the actions menu of the credential.
2. Click **Edit**.
3. Change the name, the settings, or **Expires**.
4. To replace a secret, type a new value. Gravitee never shows stored secrets, so leave a value empty to keep the stored one.
5. Click **Save changes**.

When a module can't apply the change, a warning names each object that kept the former settings of the credential, and the reason. Gravitee keeps the change to the credential.

Only the owner of a credential or an administrator can change or delete it.

## Delete a credential

To delete a credential, complete the following steps:

1. On the **Credentials** page, click the actions menu of the credential.
2. Click **Delete**.
3. Confirm the deletion.

When you delete a credential, Gravitee also deletes the values it stores for it, and you can't undo the deletion. When something still uses the credential, the dialog lists each consumer and disables **Delete**, and Gravitee refuses the deletion. Point each consumer at another credential, and then delete the credential.

## See where a credential is used

Open a credential to read its details. They include the type, owner, secret source, and expiry, and when the credential was created, last updated, and last replaced. The **Used by** card lists the consumers of the credential.

## Verification

To verify the credential works as expected, follow these steps:

1. Check that **Credential created** is shown after you click **Create credential**.
2. Check that the credential appears in the **Credentials** list with the type and expiry you set.
3. Open the credential and check that **Secret source** reads **Stored by Gravitee** or **References existing secrets**.
4. If you replaced a secret, check that **Secret last replaced** shows the new date.
