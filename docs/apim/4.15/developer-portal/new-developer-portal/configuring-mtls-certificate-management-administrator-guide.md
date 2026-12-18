---
description: Enable self-service mTLS certificate management for Developer Portal 4.13 application owners. Follow the steps as an administrator.
---

# Configure mTLS certificate management (administrator guide)

This guide shows administrators how to enable the self-service mTLS certificate management feature for application owners in the new Developer Portal.

## Prerequisites

- APIM 4.11.2 or later, running with an Enterprise Edition license. The **Portal capabilities** section of the **Settings** page of the Portal Settings, which holds the **Enable mTLS Certificate Management** toggle, is hidden from the Management Console when no Enterprise license is active.
- The new Developer Portal is enabled for the environment. This sets the `portal.next.access.enabled` parameter and is controlled by the **Enable the New Developer Portal** toggle in the **New Developer Portal** section of the portal settings page in the Management Console.
- You have permission to edit portal settings for the environment (`environment-settings-u`).

## Enable the feature

The feature is controlled by a single environment-scoped parameter, `portal.next.mtls.enabled`, which defaults to disabled. You toggle it from the Management Console.

1. In the Management Console sidebar, click **Portal Settings**. The Portal Settings open in a new browser tab.

    <figure><img src="../../.gitbook/assets/subscription-forms-console-portal-settings.png" alt="The Console sidebar with the Portal Settings entry"><figcaption><p>Portal Settings entry in the Management Console sidebar</p></figcaption></figure>

2. Click **Settings**.

    <figure><img src="../../.gitbook/assets/portal-settings-settings-page.png" alt="The Settings page of the Portal Settings, with Settings highlighted in the menu"><figcaption><p>Settings page of the Portal Settings</p></figcaption></figure>

3. In the **Portal capabilities** section, turn on the **Enable mTLS Certificate Management** toggle.

    <figure><img src="../../.gitbook/assets/portal-settings-enable-mtls.png" alt="The Portal capabilities section with Enable mTLS Certificate Management turned on and highlighted, above the unsaved changes bar and its Save button"><figcaption><p>Enable mTLS Certificate Management toggle in the on position</p></figcaption></figure>

4. Click **Save** to apply the change.

The toggle takes effect immediately for the current environment. Application owners with `APPLICATION_DEFINITION[UPDATE]` on an application now see a **Certificates** section inside the edit form on the application's **Settings & Security** tab in the new Developer Portal. Read-only users can't reach the section — the Certificates component is only rendered in the edit view.

## Enable CSR upload and certificate download

Two more environment-scoped parameters extend the feature. Both default to disabled and are controlled independently, so enabling one doesn't affect the other. The Management Console has no toggle for either of them. You set them with the Management API.

| Parameter | Effect when `true` |
|:----------|:-------------------|
| `portal.next.csrUpload.enabled` | Application owners can submit a certificate signing request (CSR) from the new Developer Portal. |
| `portal.next.certificateDownload.enabled` | A **Download** button appears in the **Certificates** section of an application. |

The **Download** and **Submit CSR** buttons are in the **Certificates** section, which is hidden unless **Enable mTLS Certificate Management** is turned on.

1. Send `GET /management/organizations/{orgId}/environments/{envId}/settings` to read the current portal settings.
2. In the response, set `portalNext.csrUpload.enabled` or `portalNext.certificateDownload.enabled` to `true`.
3. Send the modified settings with `POST /management/organizations/{orgId}/environments/{envId}/settings`.

Enabling CSR upload doesn't issue certificates by itself. A signing service must read the requests and post the issued certificates. For the endpoints and the **CSR Upload** notification, see [mTLS certificate management API reference](../../configure-and-manage-the-platform/management-api/mtls-certificate-management-api-reference.md#management-api-v2). To subscribe an application to the **CSR Upload**, **Certificate Uploaded**, and **Certificate Expiry** notifications, see [Certificate notifications](../../configure-and-manage-the-platform/gravitee-gateway/notifications.md#certificate-notifications).

## Disable the feature

Turn off the **Enable mTLS Certificate Management** toggle and click **Save**. Existing certificates aren't deleted. They keep authenticating the existing mTLS subscriptions, and administrators keep managing them from the Console, but application owners can no longer view or manage them from the new Developer Portal. Re-enable the toggle to restore access.

## Verification

To verify the toggle is working as expected, follow these steps:

1. Sign in to the new Developer Portal as a user with `APPLICATION_DEFINITION[UPDATE]` on an application.
2. Go to **Applications** and click the application.
3. On the **Settings & Security** tab, click **Edit**.
4. Scroll to the **Certificates** section at the bottom of the edit form. With the toggle enabled, the section is visible. With the toggle disabled, the section is hidden.
