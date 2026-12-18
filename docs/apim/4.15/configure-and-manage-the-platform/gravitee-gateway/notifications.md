---
description: Set up alerts and notifications based on events the API Management 4.14 Gateway recognizes. Learn what you can be notified about.
metaLinks:
  alternates:
    - notifications.md
---

# Configure notifications for your APIs

## Overview

Gravitee allows you to set up alerts and notifications based on events recognized by the Gateway. You can [set up notifications](notifications.md#configure-notifications-for-your-apis) that appear in the Gravitee API Management Console or that are sent to Gravitee users via email. You can also [create custom alerts](alerts.md) based on user-defined rules and conditions.

## Configure notifications for your APIs

APIM includes 3 categories of notifications and 3 types of notifiers. Their purpose and configuration are described below, along with customization via templates.

### Notifications

{% tabs %}
{% tab title="Portal" %}
Portal notifications relate to the platform and include the following:

<table><thead><tr><th width="265">Name</th><th>What triggers it?</th></tr></thead><tbody><tr><td>First Login</td><td>User logs in for the first time</td></tr><tr><td>Group invitation</td><td>User is invited in a group</td></tr><tr><td>Message</td><td>Custom message is sent to an Environment Role via notification</td></tr><tr><td>New Support Ticket</td><td>New support ticket is created</td></tr><tr><td>Password Reset</td><td>Password is reset</td></tr><tr><td>User Created</td><td>New user is created</td></tr><tr><td>User Registered</td><td>User is registered</td></tr><tr><td>User Registration Request</td><td>New user is created and automatic validation is disabled</td></tr></tbody></table>

To subscribe to Portal notifications, go to **APIM Console > Settings > Notifications**:

<figure><img src="../../.gitbook/assets/portal_notifications.png" alt="The portal notification settings page, listing subscribable user, support, and group events with all checkboxes cleared."><figcaption></figcaption></figure>
{% endtab %}

{% tab title="API" %}
API notifications relate to a specific API and include the following:

<table><thead><tr><th width="268.5">Name</th><th>What triggers it?</th></tr></thead><tbody><tr><td>Accept API review</td><td>API review is accepted</td></tr><tr><td>API Deprecated</td><td>API is deprecated</td></tr><tr><td>API key Expired</td><td>API key is expired</td></tr><tr><td>API key Renewed</td><td>API key is renewed</td></tr><tr><td>API key Revoked</td><td>API key is revoked</td></tr><tr><td>API Started</td><td>API is started</td></tr><tr><td>API Stopped</td><td>API is stopped</td></tr><tr><td>Ask for API review</td><td>API is ready for review</td></tr><tr><td>Message</td><td>Custom message is sent to an Application Role via notification</td></tr><tr><td>New Rating</td><td>New rating is submitted</td></tr><tr><td>New Rating Answer</td><td>New answer is submitted</td></tr><tr><td>New Subscription</td><td>Subscription is created</td></tr><tr><td>New Support Ticket</td><td>New support ticket is created</td></tr><tr><td>Reject API review</td><td>API review is rejected</td></tr><tr><td>Subscription Accepted</td><td>Subscription is accepted</td></tr><tr><td>Subscription Closed</td><td>Subscription is closed</td></tr><tr><td>Subscription Paused</td><td>Subscription is paused</td></tr><tr><td>Subscription Rejected</td><td>Subscription is rejected</td></tr><tr><td>Subscription Resumed</td><td>Subscription is resumed</td></tr><tr><td>Subscription Transferred</td><td>Subscription is transferred</td></tr></tbody></table>

To subscribe to notifications related to a specific API:

1. Log in to your **APIM Console**
2. Select **APIs**, from the left nav
3. Select your API
4. Select **Configuration** from the inner left nav
5. Select the **Notifications** header

<figure><img src="../../.gitbook/assets/A 1 config notifications.png" alt="The Notifications tab of an API&#x27;s Configuration page, listing a portal notification with no events and a mail notification subscribed to 24 events."><figcaption></figcaption></figure>

From here, you can either edit an existing notification or click **+ Add notification** to create a new one.
{% endtab %}

{% tab title="Application" %}
Application notifications relate to a specific application and include the following:

| Name                     | What triggers it?             |
| ------------------------ | ----------------------------- |
| New Subscription         | Subscription is created       |
| New Support Ticket       | New support ticket is created |
| Subscription Accepted    | Subscription is accepted      |
| Subscription Closed      | Subscription is closed        |
| Subscription Paused      | Subscription is paused        |
| Subscription Rejected    | Subscription is rejected      |
| Subscription Resumed     | Subscription is resumed       |
| Subscription Transferred | Subscription is transferred   |
| CSR Upload               | A certificate signing request (CSR) is uploaded for the application |
| Certificate Uploaded     | A client certificate is added to the application |
| Certificate Expiry       | A client certificate is about to expire |

The three certificate events are in the **Certificate** category. For more information, see [Certificate notifications](notifications.md#certificate-notifications).

To subscribe to notifications related to a specific application, go to **APIM Console >** **Applications**, select the application, and click **Notification settings**.

<figure><img src="../../.gitbook/assets/1 not 1.png" alt="The Notifications page of an application, listing a portal notification with no events and a default mail notification subscribed to eight events."><figcaption></figcaption></figure>

Click a notification's pencil icon to edit which notification events you're subscribed to.

<figure><img src="../../.gitbook/assets/1 not 2.png" alt="The Edit Default Mail Notifications dialog, with a no-reply recipient address and subscription and support events ticked."><figcaption></figcaption></figure>

To add a notification, click **+ Add notification** and follow the notification creation process. For more information on notifications and how to configure them, see [Notifications](notifications.md).
{% endtab %}
{% endtabs %}

### Manage application metadata

An application's metadata is in the **Notification Template metadata** section of its **Notification settings** page.

To add metadata to an application:

1. Open **Applications**.
2. Select the application.
3. Click **Notification settings**.
4. Scroll to the **Notification Template metadata** section.
5. Click **Add Notification Template Metadata**.
6. Enter a **Name**. It can't match the name of another entry in the application, regardless of case.
7. Select a **Format**: **string**, **numeric**, **boolean**, **date**, **mail**, or **url**.
8. Enter or select the value.
9. Click **Save**.

To edit an entry, click its pencil icon. You can change its name and value, but not its format. To delete an entry, click its trash icon, and then click **Delete**.

You can also manage application metadata with the [Management API](../../management-api-reference.md) or the [Gravitee Kubernetes Operator](../../../../gko/4.13/overview/custom-resource-definitions/application.md). If you created the application with the Gravitee Kubernetes Operator, its metadata is read-only in the Console.

### Certificate notifications

The **CSR Upload**, **Certificate Uploaded**, and **Certificate Expiry** application notification hooks are in the **Certificate** category. They aren't included in the default mail notification of a newly created application. To receive them, edit the application's notification, or add a notification, and select these events. You can deliver them through any notifier: Portal, email, or webhook.

The following table describes the content of each notification by hook:

| Hook | Email | Portal | Webhook `clientCertificate` fields |
|:-----|:------|:-------|:-----------------------------------|
| **CSR Upload** | Subject: "CSR uploaded for application [application name]". The body includes the application name, the user's display name when available, the application ID, and the CSR PEM. | Title: "[application name] CSR Uploaded". The message states that a CSR was uploaded for the application. It doesn't include the PEM. | `id`, which is the CSR request ID, and `pem` |
| **Certificate Uploaded** | Subject: "Certificate uploaded for [application name]". The body includes the application name and the certificate PEM, when available. | Title: "Certificate uploaded". The message states that a client certificate was added to the application. It doesn't include the PEM. | `id`, which is the certificate ID, `name`, `pem`, and `expiresAt` |
| **Certificate Expiry** | Subject: "Certificate for [application name] expires on [date]". The body includes the certificate name, the application name, and the expiration date. It doesn't include the PEM. | Title: "Certificate expiring". The message includes the certificate name, the application name, and the expiration date. It doesn't include the PEM. | `id`, which is the certificate ID, `name`, and `expiresAt` |

Dates use the `yyyy-MM-dd` format. The **Certificate Expiry** notification uses the earlier of the certificate's not-after date and its configured end date as the expiration date.

For these hooks, the webhook notifier adds a `clientCertificate` object to the JSON body. The object contains only the fields listed in the preceding table for the hook. `expiresAt` is omitted when it has no value.

If a notification can't be sent, the underlying operation still succeeds. A certificate upload or CSR submission isn't canceled because of a notification failure. Notifications are skipped without an error when the certificate data is missing.

### Notifiers

{% tabs %}
{% tab title="Portal" %}
The Portal notifier is the default notifier and sends messages to users logged in to the Developer Portal. Notifications appear in the Portal or Management Console.

They can be displayed by clicking the bell icon in the header menu of APIM Console:

<div align="left"><figure><img src="../../.gitbook/assets/console_notification_link.png" alt="The console header with the notifications bell opened, showing a panel that reads &quot;0 notification&quot;." width="375"><figcaption></figcaption></figure></div>

In the Developer Portal, notifications are displayed in a page accessible from the user menu:

<div align="left"><figure><img src="../../.gitbook/assets/portal_notification_link.png" alt="The developer portal account menu expanded, listing My account, Contact, Tickets, Notifications, Administration, and Sign out." width="188"><figcaption></figcaption></figure></div>

The templates of Portal notifications can be customized in **Settings**. For more information, see [Templates](notifications.md#templates).
{% endtab %}

{% tab title="Email" %}
Email notifiers send an email to a specific list of email addresses. To create a new email notifier:

1. Define the email notifier (who the email notification will come from).
2. Define the email list (who the email notification will be sent to). Multiple emails can be added as long as they are separated by a `,` or a `;`.
3. Subscribe to the desired notifications.

{% hint style="info" %}
A default email notifier is created for every API. All notifications are preselected and email is sent to the primary owner.
{% endhint %}

<figure><img src="../../.gitbook/assets/Configure notifications.gif" alt="An animation that opens an API from the API list, selects its Notifications settings, and configures a default mail notifier with subscription and API key events ticked."><figcaption></figcaption></figure>

The [templates](notifications.md#templates) of email notifications can be customized in **Settings.**
{% endtab %}

{% tab title="Webhook" %}
Webhook notifiers send an HTTP POST request to a configured URL. The request contains two headers and a JSON body representing the message. The headers are:

* `X-Gravitee-Event` : Contains the event ID (e.g., `API_KEY_REVOKED`)
* `X-Gravitee-Event-Scope` : Contains the type of notification (e.g., `API`)

The JSON body is similar to the following (depending on the notification type, some fields may not be present in the body):

```json
{
  "event": "",
  "scope": "",
  "api": {
    "id": "",
    "name": "",
    "version": ""
  },
  "application": {
    "id": "",
    "name": ""
  },
  "owner": {
    "id": "",
    "username": "",
    "owner": ""
  },
  "plan": {
    "id": "",
    "name": "",
    "security": "",
    "plan": ""
  },
  "subscription": {
    "id": "",
    "status": "",
    "subscription": ""
  }
}
```

To create a Webhook notifier:

1. Click the plus icon ![plus icon](../../.gitbook/assets/plus-icon.png).
2. Choose the **Default Webhook Notifier** type and give the notifier a name.
3. Add the URL which APIM will call to send notifications.
4. Subscribe to the desired notifications.
{% endtab %}
{% endtabs %}

### Templates

Email and Portal notification templates are based on HTML and YML files, located here:

```sh
templates:
  path: ${gravitee.home}/templates
```

These templates can be overridden in **APIM Console > Organization > Notifications > Templates**:

<figure><img src="../../.gitbook/assets/template_notifications.png" alt="The organization-level notification Templates page, listing API templates such as API Deployed, API Deprecated, and API-Key Expired, with two marked Custom."><figcaption></figcaption></figure>

Email templates that are sent for specific actions and not related to a notification can be customized. Typically, these emails are intended for specific users.

The `header.html` file that is included by default in all email templates can also be customized.

<figure><img src="../../.gitbook/assets/templates_to_include.png" alt="The lower part of the notification Templates page, showing the Templates for alert section and a Templates to include section containing header.html."><figcaption></figcaption></figure>

#### Customize a template

Portal and email notifiers can be configured for most notifications. To customize a template, toggle the switch **Override default template** and update the title and/or content.

<div><figure><img src="../../.gitbook/assets/override_default_off.png" alt="The header.html notification template with the Override default template toggle switched off and the content field read-only."><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/override_default_on.png" alt="The header.html notification template with the Override default template toggle switched on, the content field editable, and an unsaved changes bar offering Discard and Save."><figcaption></figcaption></figure></div>

The available attributes are summarized below. Use the [Apache Freemarker template engine](https://freemarker.apache.org/) to add specific information to templates, e.g., ${user.name} or ${api.metadata\['foo-bar']}.

| API               | Application      | Group            | Plan               | Owner/User  | Subscription |
| ----------------- | ---------------- | ---------------- | ------------------ | ----------- | ------------ |
| name              | name             | name             | name               | username    | status       |
| description       | description      | -                | description        | firstname   | request      |
| version           | type             | -                | order              | lastname    | reason       |
| role              | status           | -                | publishedAt (Date) | displayName | processedAt  |
| metadata (Map)    | role             | -                | closedAt (Date)    | email       | startingAt   |
| deployedAt (Date) | -                | -                | -                  | -           | endingAt     |
| createdAt (Date)  | createdAt (Date) | createdAt (Date) | createdAt (Date)   | -           | closedAt     |
| updatedAt (Date)  | updatedAt (Date) | updatedAt (Date) | updatedAt (Date)   | -           | subscribedAt |

{% code title="Example template" %}
```ftl
<html>
	<body style="text-align: center;">
		<header>
			<#include "header.html" />
		</header>
		<div style="margin-top: 50px; color: #424e5a;">
			<h3>Hi ${owner.username},</h3>
			<p>The API Key <code>${apiKey}</code> has been expired.
		</p>
	</body>
</html>
```
{% endcode %}
