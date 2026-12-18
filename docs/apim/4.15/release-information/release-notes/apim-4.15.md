---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## Highlights

* An application owner can submit a certificate signing request when creating an application instead of providing a client certificate, and download a certificate from the application's settings.

## New Features

#### **Webhook: Discard messages that are no longer valid**

* A webhook subscription can set a **Validity condition** in its retry settings. The gateway checks it before the first attempt, after each failed attempt, and before each retry. When it's `false`, the message is discarded: it's acknowledged, never sent to the Dead Letter Queue, and it never stops the subscription.
* Discards are counted in an `INFO` log line per subscription, and the webhook log entry of a discarded message shows the discard in its timeline.
* For more information, see [Webhook](../../create-and-configure-apis/configure-v4-apis/entrypoints/webhook.md#validity-condition).

#### **Webhook: Choose which responses are retried**

* A webhook subscription can set a **Retry condition** in its retry settings, for example `{#webhookResponse.status >= 500 or #webhookResponse.status == 404}`, so that a callback service that answers `404` while it's being redeployed doesn't lose messages. The condition can read the response status and headers.
* Connection errors, timeouts, `401`, and **No Retry** keep the default rule. A `5xx` that the condition doesn't retry ends as an exhausted `5xx` does, which stops the subscription when **interruptConsumptionOnServerError** is on.
* For more information, see [Webhook](../../create-and-configure-apis/configure-v4-apis/entrypoints/webhook.md#retry-condition).

#### **mTLS Certificate Signing Request Upload and Certificate Download**

* With `portal.next.csrUpload.enabled` set to `true` on the environment, the **Certificate Signing Request (optional)** section of the Create Application form lets an application owner upload a `.csr`, `.req`, or `.pem` file, or paste a PEM-encoded request. The CSR is validated before the application is created, and a signing service, which is an external integration, adds the certificate to the application when it issues it. A certificate isn't needed when you provide a CSR. On an existing application, the **Submit CSR** button in the **Certificates** section submits a new request that replaces the previous one.
* The Portal API exposes `POST /applications/{applicationId}/certificate-request`, which accepts a PEM-encoded PKCS#10 certificate signing request. A valid request is stored with a status of `PENDING`, and it replaces the previous request. An invalid request preserves the previous one. If a DER-encoded request is submitted, the stored value is converted to PEM. A `403` response is returned when CSR upload isn't enabled on the environment, the application is managed by Kubernetes, or the application is archived.
* With `portal.next.certificateDownload.enabled` set to `true` on the environment, a **Download** button appears in the **Certificates** section of an application's settings page. The download returns the most recently created active certificate whose end date hasn't passed, or a scheduled certificate when no active certificate exists. If no certificate is available, a `404` response is returned with the message `The application has no certificate that is not revoked.`
* CSR upload isn't available for applications managed by Kubernetes or for archived applications.
