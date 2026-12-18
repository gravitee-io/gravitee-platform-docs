---
description: Find and manage an application's subscriptions from the API Management 4.14 Console. Follow the steps to review and change them.
metaLinks:
  alternates:
    - manage-subscriptions.md
---

# Manage application subscriptions

## Subscription management

To find an application's subscriptions, log in to your APIM Console, and then select **Applications** from the menu.

<figure><img src="../../.gitbook/assets/00 sub 1.png" alt="An applications table listing a default application, an ecommerce web app, and a partner integration, all of Simple type and owned by admin."><figcaption></figcaption></figure>

Select the application you're looking for, and then select **Subscriptions** from the menu.

From the **Subscriptions** header of this page, you can view, filter, and delete subscriptions. Subscriptions are tagged by security type, the plan and API or API Product they belong to, the times at which they were created, processed, started, and ended, and their status.

In the Developer Portal, users with Subscription Update (`U`) permission on either the API or the application can view subscription details, including a paginated table of all API keys (active, revoked, and expired) with lifecycle timestamps. Active keys display a check-circle icon, while inactive keys display an X-circle icon. Users can revoke active keys and renew keys directly from the subscription details page.

### Subscription reference model

As of version 4.11.0, subscriptions use a reference model that supports both API and API Product subscriptions. Each subscription includes a `referenceType` field (`API` or `API_PRODUCT`) and a `referenceId` pointing to the parent resource. The legacy `api` field is deprecated as of version 4.11.0 and shouldn't be used for new subscriptions.

When validating subscriptions, the gateway checks API Product subscriptions first before checking API-level plans. This allows organizations to manage access at the API Product level while maintaining backward compatibility with existing API subscriptions.

<figure><img src="../../.gitbook/assets/1 app sub 1.png" alt="The Subscriptions page of an application, with API, status, and API key filters above two API key subscriptions, one pending and one accepted."><figcaption></figcaption></figure>

Use the eye icon to view subscription details.

<figure><img src="../../.gitbook/assets/1 app sub 3.png" alt="A subscription details panel, listing the identifier, API, plan, accepted status, subscriber, and creation, processing, and starting timestamps."><figcaption></figcaption></figure>

The subscription details card shows the following information:

| Row label | Content |
|:----------|:--------|
| **ID** | Subscription ID. |
| **Plan** | Plan name, security type badge, and a **Shared** badge when the API key mode is shared and the security type is API Key. |
| **Status** | Subscription status badge. |
| **Consumer status** | Shown only when a consumer status exists. |
| **Failure cause** | Shown only when a failure cause is present. |
| **Subscribed by** | Display name of the subscriber, or a dash. |
| **Application** | Application name and type, such as "Checkout - Type: SIMPLE", with a description line. |
| **Application owner** | Owner's display name and email, or a dash if no owner exists. When an email is present, a copy button copies it to the clipboard. |
| **Client ID** | The application's client ID with a copy button, or a dash with no copy button if the application has no client ID. |
| **Publisher message** | Publisher message, or a dash. |
| **Subscriber message** | Subscriber message, or a dash. |
| **Created at** | Date. |
| **Updated at** | Date. |
| **Processed at** | Date. |
| **Starting at** | Date. Not shown when the subscription status is REJECTED. |
| **Paused at** | Date. Not shown when the subscription status is REJECTED. |
| **Ending at** | Date. Not shown when the subscription status is REJECTED. |
| **Closed at** | Date. |
| **Domain** | Application domain, or a dash. |
| **Metadata** | Key-value pairs, shown only when metadata is present. |

Rows with no applicable value display a dash.

To filter subscriptions, use the **API** and **API Key** search fields and/or the **Status** drop-down menu. Subscriptions can have a status of accepted, closed, paused, pending, rejected, or resumed.

<figure><img src="../../.gitbook/assets/1 app sub 2.png" alt="The Subscriptions page with the status filter dropdown open, showing Accepted, Paused, and Pending ticked and Closed, Rejected, and Resumed clear."><figcaption></figcaption></figure>

To create a new subscription, click **+ Create a subscription** and search for the API you'd like to subscribe to. Refer to the [subscription](README.md) documentation for more information.

After subscribing to an API, the visibility of API access information depends on the plan's security type and whether the API is provider-managed (federated) or Gravitee-managed (native). For details, see [View API access information](../../govern-apis/federation/federated-apis.md#view-api-access-information).

## Subscription validation

When creating a plan, you can enable subscription auto-validation to immediately approve subscription requests. If **Auto validate subscription** is disabled, the API publisher must approve all subscription requests.

{% hint style="info" %}
To be notified of subscription validation tasks, enable [Notifications](../../configure-and-manage-the-platform/gravitee-gateway/notifications.md)
{% endhint %}

To manage subscriptions in APIM Console:

1. Log in to your APIM Console
2. Select **APIs** from the left nav
3. Select the API with subscriptions to manage
4. Select **Consumers** from the inner left nav
5. Click the **Subscriptions** header tab
6. Select the request or subscription you want to manage
7. Validate or reject the subscription
   *   If validating, fill out the **Validate your subscription** form, then click **Validate**

       <figure><img src="../../.gitbook/assets/subscription_validate 2.png" alt="The Validate your subscription dialog, with optional validation period and message fields."><figcaption><p>Validate the subscription</p></figcaption></figure>

## Shared API Keys

Under the **Shared API Keys** header, you can view the API keys that are shared with all application subscriptions that have an API\_KEY plan.

<figure><img src="../../.gitbook/assets/1 shared 1.png" alt="The API Keys panel of an application, noting that the keys are shared with all API key subscriptions, listing one active key with its creation date and a Renew button."><figcaption></figcaption></figure>

Click the **x** icon to revoke an API key, or the **Renew** button to renew it. Renewing a shared API key applies the same grace period described in [API Key plans](manage-subscriptions.md#api-key-plans), and affects every subscription of the application at once.

{% hint style="info" %}
Manage shared API keys from the application. The subscription-level **Renew**, **Revoke**, and **Expire** actions apply only to applications that use the `EXCLUSIVE` API key mode. For the equivalent API operations, see [Modifying shared API keys](../plans/api-key.md#modifying-shared-api-keys).
{% endhint %}

### Renew with a custom API key

When **Allow custom API Key** is enabled in the environment settings, the **Renew API Key** dialog has a **Custom API Key** field. **Allow custom API Key** is disabled by default. Enter the value of the new key, or leave the field empty to generate a random key. See [API Key generation](../plans/api-key.md#api-key-generation).

To renew the shared API key with a custom API key, complete the following steps:

1. Select **Applications** from the menu.
2. Select the application.
3. Select **Subscriptions** from the menu.
4. Click the **Shared API Keys** tab.
5. Click **Renew**.
6. In **Custom API Key**, enter the value of the new key.

    <figure><img src="../../.gitbook/assets/apim-shared-api-key-renew-custom.png" alt="The Renew API Key dialog over the Shared API Keys tab of an application, with docbot-shared-key-2026 entered in the Custom API Key field and the Cancel and Renew buttons"><figcaption><p>Renew the shared API key with a custom API key</p></figcaption></figure>
7. Click **Renew**.

The custom API key follows these rules:

* It has between 8 and 128 characters, and `^ # % @ \ / ; = ? | ~ ,` and the space character are invalid. Spaces at the start and the end of the value are removed.
* A value of a key of another application in the environment, even a revoked or expired one, or the value of the application's current key, is refused with `This API key cannot be used`.
* A value of an earlier key of the application, even a revoked or expired one, makes that key valid again, whether **Allow custom API Key reuse** is enabled or not. Any other value creates a new key.

Every subscription of the application moves to the new key, and the previous key stays valid for the configured grace period, two hours by default.

## API Key plans

Subscriptions to API Key plans include additional security management settings:

*   **Renew:** Generate a new API key or provide a custom API key. The previous key stays valid for a grace period, measured from the moment the new key is created, so that consumers have time to switch over. It then expires automatically. The grace period is two hours by default. You set it per environment on the **Security Plan Types** page of the Gamma console. You can also set it through the Management API environment settings as `plan.security.apiKeyRenewal.previousKeyExpiry`, an ISO-8601 duration such as `PT72H`.

    <figure><img src="../../.gitbook/assets/subscription_api key renew.png" alt="The Renew your API Key dialog, warning that the previous key will no longer be valid in two hours."><figcaption><p>Renew an API key</p></figcaption></figure>
*   **Revoke:** Immediately invalidate an existing API key. This option is reversible.

    <figure><img src="../../.gitbook/assets/subscription_api key revoke.png" alt="The Revoke your API Key dialog, asking to confirm revoking the subscription&#x27;s API key."><figcaption><p>Revoke an API key</p></figcaption></figure>
*   **Expire:** Set a date/time to automatically invalidate an existing API key

    <figure><img src="../../.gitbook/assets/subscription_api key expire.png" alt="The Change your API Key&#x27;s expiration date dialog, with an empty expiry date field and the confirm button disabled."><figcaption><p>Expire an API key</p></figcaption></figure>

### Custom API Key Reuse

When custom API key reuse is enabled, controlled by the `plan.security.apikey.allowCustomReuse.enabled` property and the Console toggle, you can reactivate inactive custom API keys for new subscriptions. This allows you to reuse a custom API key value that was previously revoked or expired. For more information, see [Reuse Custom API Keys](reuse-custom-api-keys.md).
