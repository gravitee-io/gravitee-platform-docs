---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## Highlights

* An application owner can submit a certificate signing request when creating an application instead of providing a client certificate, and download a certificate from the application's settings.
* Administrators can receive webhook notifications for CSR uploads, certificate uploads, and certificate expiry events, and two new environment-scoped parameters extend the mTLS certificate management feature.

## New Features

#### **mTLS Certificate Signing Request Upload and Certificate Download**

* With `portal.next.csrUpload.enabled` set to `true` on the environment, the **Certificate Signing Request (optional)** section of the Create Application form lets an application owner upload a `.csr`, `.req`, or `.pem` file, or paste a PEM-encoded request. The CSR is validated before the application is created, and a signing service, which is an external integration, adds the certificate to the application when it issues it. A certificate isn't needed when you provide a CSR. On an existing application, the **Submit CSR** button in the **Certificates** section submits a new request that replaces the previous one.
* The Portal API exposes `POST /applications/{applicationId}/certificate-request`, which accepts a PEM-encoded PKCS#10 certificate signing request. A valid request is stored with a status of `PENDING`, and it replaces the previous request. An invalid request preserves the previous one. If a DER-encoded request is submitted, the stored value is converted to PEM. A `403` response is returned when CSR upload isn't enabled on the environment, the application is managed by Kubernetes, or the application is archived.
* With `portal.next.certificateDownload.enabled` set to `true` on the environment, a **Download** button appears in the **Certificates** section of an application's settings page. The download returns the most recently created active certificate whose end date hasn't passed, or a scheduled certificate when no active certificate exists. If no certificate is available, a `404` response is returned with the message `The application has no certificate that is not revoked.`
* CSR upload isn't available for applications managed by Kubernetes or for archived applications.

#### **Certificate Lifecycle Webhook Notifications and Environment-Scoped Parameters**

* Three new webhook hooks under the **Certificate** category, **CSR Upload**, **Certificate Uploaded**, and **Certificate Expiry**, let administrators subscribe applications to receive email and Developer Portal notifications whenever a CSR is submitted, a certificate is uploaded, or a certificate is approaching expiration.
* These webhook hooks aren't included in the default mail subscription for newly created applications, so administrators must manually subscribe applications to them. Each hook sends an email and a Developer Portal notification with details such as the application name, certificate name, and expiration date, though PEM content is omitted from Developer Portal notifications.
* Webhook payloads include a `clientCertificate` object with the certificate `id`, `name`, `pem`, and `expiresAt` fields, where `pem` is always omitted for certificate expiry events and `expiresAt` is formatted as `yyyy-MM-dd`. If a notification can't be sent, the underlying operation, such as a certificate upload or CSR submission, still succeeds.
* Two additional environment-scoped parameters extend the mTLS certificate management feature. Both default to disabled and are controlled independently, so enabling one doesn't affect the other. Neither parameter has a toggle in the Management Console, so administrators set them with the Management API.
* The **Certificate Expiry** notification uses the earlier of the certificate's not-after date and the configured end date as the expiration date, and notifications are silently skipped when certificate data is missing without raising an error.
