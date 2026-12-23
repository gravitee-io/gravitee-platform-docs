---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## Highlights

* An application owner can submit a certificate signing request when creating an application instead of providing a client certificate, and download a certificate from the application's settings.
* The subscription details card in the Console now shows the application owner and the application client ID, each with a copy button.

## New Features

#### **mTLS Certificate Signing Request Upload and Certificate Download**

* With `portal.next.csrUpload.enabled` set to `true` on the environment, the **Certificate Signing Request (optional)** section of the Create Application form lets an application owner upload a `.csr`, `.req`, or `.pem` file, or paste a PEM-encoded request. The CSR is validated before the application is created, and a signing service, which is an external integration, adds the certificate to the application when it issues it. A certificate isn't needed when you provide a CSR. On an existing application, the **Submit CSR** button in the **Certificates** section submits a new request that replaces the previous one.
* The Portal API exposes `POST /applications/{applicationId}/certificate-request`, which accepts a PEM-encoded PKCS#10 certificate signing request. A valid request is stored with a status of `PENDING`, and it replaces the previous request. An invalid request preserves the previous one. If a DER-encoded request is submitted, the stored value is converted to PEM. A `403` response is returned when CSR upload isn't enabled on the environment, the application is managed by Kubernetes, or the application is archived.
* With `portal.next.certificateDownload.enabled` set to `true` on the environment, a **Download** button appears in the **Certificates** section of an application's settings page. The download returns the most recently created active certificate whose end date hasn't passed, or a scheduled certificate when no active certificate exists. If no certificate is available, a `404` response is returned with the message `The application has no certificate that is not revoked.`
* CSR upload isn't available for applications managed by Kubernetes or for archived applications.

## Improvements

APIM 4.15 adds the following improvements.

#### **Subscription Details Card**

* The subscription details card now includes **Application owner** and **Client ID** rows. You can see who owns the subscribing application and which client ID it uses without leaving the card.
* The **Application owner** row shows the owner's display name and email. When an email is present, a copy button copies it to the clipboard.
* The **Client ID** row shows the application's client ID with a copy button. When the application has no client ID, the row shows a dash and no copy button.

#### **Webhook logs: One entry per message**

* Each webhook log entry now describes one message: its own delivery attempts, request timestamp, response time, and last response status. In 4.14 and earlier, the entries of a subscription could share one timeline and show the status or times of another message.
* Every attempt that doesn't end with a `2xx` response adds a timeline entry, including a final `404` or `401`, which added none before. The retry count is the number of attempts sent minus one.
* Delivery doesn't change: a message is retried, sent to the Dead Letter Queue, or stops the subscription as before.
* For more information, see [Webhook](../../create-and-configure-apis/configure-v4-apis/entrypoints/webhook.md).
