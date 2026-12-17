---
description: Upload, rotate, and delete mTLS client certificates for your Developer Portal 4.13 application. Follow the steps as an owner.
---

# Create and manage mTLS certificates (application owner guide)

This guide shows application owners how to upload, rotate, and delete mTLS client certificates for their applications from the new Developer Portal.

## Prerequisites

* The new Developer Portal is enabled for your environment (`portal.next.access.enabled`).
* Your administrator has turned on the **Enable mTLS Certificate Management** toggle in the **Portal capabilities** section of the **Settings** page of the Portal Settings in the Management Console. Without this toggle the Certificates section isn't shown. For details, see [Configuring mTLS certificate management (administrator guide)](configuring-mtls-certificate-management-administrator-guide.md).
* You have `APPLICATION_DEFINITION[UPDATE]` on the application. The Certificates section is rendered inside the application's edit form, so `APPLICATION_DEFINITION[READ]` alone isn't enough to view or manage certificates from the new Developer Portal.
* Your certificate is a valid X.509 certificate in PEM format. CA certificates aren't accepted.

## Open the Certificates section

1.  Sign in to the new Developer Portal.

    <figure><img src="../../.gitbook/assets/new-portal-homepage.png" alt="The developer portal home page, showing a welcome headline, Explore all APIs and Get started buttons, a banner image, and a toolkit section below."><figcaption><p>New Developer Portal homepage</p></figcaption></figure>
2.  Go to **Applications**.

    <figure><img src="../../.gitbook/assets/new-portal-applications-list.png" alt="The Applications page of the developer portal, showing three application cards with their descriptions."><figcaption><p>Applications list in the new Developer Portal</p></figcaption></figure>
3.  Click the application you want to manage. The application opens on the **Settings & Security** tab in view mode.

    <figure><img src="../../.gitbook/assets/new-portal-application-settings-security-read.png" alt="The Settings and Security tab of an application in the developer portal, showing its type, creation date, domain, and security type above the description."><figcaption><p>Settings &#x26; Security tab in view mode, showing the Edit button</p></figcaption></figure>
4. Click **Edit**. The **Settings & Security** tab switches to edit mode and displays the **Application details** form.
5.  Scroll to the **Certificates** section at the bottom of the form.

    <figure><img src="../../.gitbook/assets/new-portal-application-edit-certificates-empty.png" alt="The Settings and Security tab in edit mode, showing application name, description, domain, type, and client ID fields above an empty Certificates panel with an Upload certificate button."><figcaption><p>Certificates section in its empty state, inside the edit form</p></figcaption></figure>

    If no certificate has been uploaded yet, the section shows the empty state message _"No mTLS certificates added"_. Once one or more certificates exist, the section displays the **Active certificates** and **Certificate history** tabs.

## Upload a certificate

1.  In the **Certificates** section, click **Upload certificate**. The **Add certificate** dialog opens on the **Upload** step.

    <figure><img src="../../.gitbook/assets/new-portal-add-certificate-upload-step.png" alt="The Add certificate dialog at the Upload step, with an empty certificate name, a field to paste a PEM certificate, and a file chooser accepting .pem, .crt, and .cer files."><figcaption><p>Upload step of the Add certificate dialog</p></figcaption></figure>
2. In the **Certificate Name** field, enter a name for the certificate. The name can be up to 255 characters.
3. Provide the PEM-encoded certificate body in one of two ways:
   * Under **Paste certificate**, paste the PEM content into the **Certificate (PEM)** text area.
   * Under **Upload file**, click **Choose file (`.pem`, `.crt`, `.cer`)** and select a certificate file from your local machine. If the **Certificate Name** field is empty, the portal fills it with the file name, without the extension.
4. Click **Continue**. The portal sends the PEM to Gravitee for validation. If the certificate is valid, the wizard advances to the **Configure** step and pre-fills **Active until (optional)** with the certificate's expiration date. If validation fails, an inline error appears and you stay on the **Upload** step.
5. On the **Configure** step, optionally adjust **Active until (optional)**. The date can't be earlier than today.
6. If another certificate is already active for this application, the **Configure** step also shows a **Grace period end for current certificate** field, which is required. Set the date on which the currently active certificate is revoked. Both certificates remain active until that date, so clients can cut over without downtime. The grace period end can't be later than the **Active until** date of the currently active certificate, when one is set. For how the revocation happens, see [mTLS certificate management for applications](../../secure-and-expose-apis/applications/mtls-certificate-management-for-applications-overview-and-concepts.md).
7. Click **Continue**. The wizard advances to the **Confirm** step and displays the **Certificate Summary**.
8. Review the summary and click **Add Certificate**. The new certificate is created, and if a grace period was set, the currently active certificate's end date is updated to match.

## View certificates

In the **Certificates** section, two tabs organize certificates by state:

* **Active certificates** lists the certificates with the status `ACTIVE`, `ACTIVE_WITH_END`, or `SCHEDULED`.
* **Certificate history** lists the certificates with the status `REVOKED`, that is, the certificates whose **Active until** date has passed.

Each row displays:

| Column         | Description                                                                                                                   |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Name           | The certificate's display name.                                                                                               |
| Uploaded       | The date the certificate was uploaded.                                                                                        |
| Expiry date    | The **Active until** date of the certificate. Empty when no end date is set.                                                  |
| Status         | **Active**, **Active with end**, **Scheduled**, or **Revoked**.                                                               |
| Days Remaining | The number of days until the **Active until** date, or **Expired** once that date has passed. Empty when no end date is set. |

## Delete a certificate

1. In the **Active certificates** tab or the **Certificate history** tab, click **Delete certificate** on the certificate row.
2. In the **Delete certificate** dialog, click **Delete**.
3. If the certificate you're deleting is the only active certificate left on the application, a **Warning** dialog asks you to confirm that no active certificate will remain. Click **Cancel** on either dialog to abort the deletion.

Deleting removes the certificate from APIM. A certificate that reaches its **Active until** date isn't deleted. It moves to the **Certificate history** tab, where you delete it if you no longer need the record.

If the application still has active mTLS subscriptions and you try to delete its last active certificate, Gravitee rejects the request to prevent leaving those subscriptions without a valid certificate. Upload a replacement first or delete the subscriptions, then retry.

## Submit a certificate signing request

If your administrator has set `portal.next.csrUpload.enabled` to `true` on the environment, you can submit a certificate signing request (CSR) instead of providing a client certificate directly. The setting is `false` by default. For how an administrator turns it on, see [Configure mTLS certificate management (administrator guide)](configuring-mtls-certificate-management-administrator-guide.md#enable-csr-upload-and-certificate-download).

Gravitee doesn't issue the certificate itself. When you submit a CSR, Gravitee triggers the **CSR Upload** application notification. A signing service, which is an external integration, learns about the request from that notification, signs it, and adds the issued certificate to the application through the Management API. For the endpoints the signing service uses, see [Management API v2](../../configure-and-manage-the-platform/management-api/mtls-certificate-management-api-reference.md#management-api-v2).

You can submit a CSR when you create an application, or later on an existing application.

### Submit a CSR when you create an application

The CSR is validated before the application is created.

The **Certificate Signing Request (optional)** section appears under the **Security** section of the Create Application form. You can upload a `.csr`, `.req`, or `.pem` file, or paste a PEM-encoded request into the text area. Binary (DER) requests can't be pasted. Upload them as a file instead. A certificate isn't needed when you provide a CSR.

### Submit a CSR on an existing application

1. Open the **Certificates** section by following the steps in [Open the Certificates section](#open-the-certificates-section).
2. Click **Submit CSR**.
3. Click **Choose file (.csr, .req, .pem)** and select a file, or paste a PEM-encoded request into **Certificate signing request (PEM)**.
4. Click **Submit request**.

The **Certificates** section shows a **Certificate signing request sent** banner. The request is listed in the **Active certificates** tab with the status **Pending** and its submission date. Your current certificates stay active, and the new certificate is added to the application once the signing service issues it. A new request replaces the one you sent before.

### Limits

CSR upload isn't available for applications managed by Kubernetes or for archived applications.

## Download a certificate

If your administrator has set `portal.next.certificateDownload.enabled` to `true` on the environment, you can download the latest certificate of an application. The setting is `false` by default. For how an administrator turns it on, see [Configure mTLS certificate management (administrator guide)](configuring-mtls-certificate-management-administrator-guide.md#enable-csr-upload-and-certificate-download).

1. Open the **Certificates** section by following the steps in [Open the Certificates section](#open-the-certificates-section).
2. Click **Download**. The **Download** button appears only when the application has at least one certificate.

The download returns the most recently created certificate that is active and whose end date hasn't passed. If no certificate is active, it returns a scheduled certificate. For the selection rules and the errors, see [Download a certificate](../../configure-and-manage-the-platform/management-api/mtls-certificate-management-api-reference.md#download-a-certificate) in the API reference.

## Verification

To verify mTLS certificate management is working as expected, follow these steps:

1. Sign in to the new Developer Portal.
2. Go to **Applications** and click your application.
3. On the **Settings & Security** tab, click **Edit**.
4. Scroll to the **Certificates** section and confirm it's visible.
5. Upload a test certificate by following the steps above. After submission, the certificate appears in the **Active certificates** tab with the status **Active** or **Active with end**.
6. Delete the test certificate. After confirmation, it disappears from the list.
