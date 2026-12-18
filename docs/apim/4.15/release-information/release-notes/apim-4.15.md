---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## Highlights

* An application owner can submit a certificate signing request when creating an application instead of providing a client certificate, and download a certificate from the application's settings.
* Environment admins choose in the Gamma console whether new users get a default application in their environment.

## New Features

APIM 4.15 adds the following features.

#### **Default application creation per environment**

* The **Create a default application on first login** switch on the **Client Registration** page of the Gamma console turns default application creation on or off for one environment. See [Turn off default applications on first login](https://documentation.gravitee.io/platform-management/environment/system-and-security/configure-client-registration#turn-off-default-applications-on-first-login).
* The switch is on by default, so upgrading changes nothing. Existing default applications are kept, whatever the switch is set to.
* Setting `user.login.defaultApplication` to `false` still turns creation off for the whole installation, and now also locks the switch in every environment. A value of `true`, which the Helm chart sets by default, leaves the choice to each environment.
* When this switch is off, new consumers in the New Developer Portal cannot create an application during subscription, and without one they cannot subscribe. Turn the switch off only if your consumers can [create an application](../../developer-portal/new-developer-portal/create-an-application.md) first, or obtain one some other way.
* For more information, see [Turn off default applications](../../configure-and-manage-the-platform/manage-organizations-and-environments/applications.md#turn-off-default-applications).

#### **mTLS Certificate Signing Request Upload and Certificate Download**

* With `portal.next.csrUpload.enabled` set to `true` on the environment, the **Certificate Signing Request (optional)** section of the Create Application form lets an application owner upload a `.csr`, `.req`, or `.pem` file, or paste a PEM-encoded request. The CSR is validated before the application is created, and a signing service, which is an external integration, adds the certificate to the application when it issues it. A certificate isn't needed when you provide a CSR. On an existing application, the **Submit CSR** button in the **Certificates** section submits a new request that replaces the previous one.
* The Portal API exposes `POST /applications/{applicationId}/certificate-request`, which accepts a PEM-encoded PKCS#10 certificate signing request. A valid request is stored with a status of `PENDING`, and it replaces the previous request. An invalid request preserves the previous one. If a DER-encoded request is submitted, the stored value is converted to PEM. A `403` response is returned when CSR upload isn't enabled on the environment, the application is managed by Kubernetes, or the application is archived.
* With `portal.next.certificateDownload.enabled` set to `true` on the environment, a **Download** button appears in the **Certificates** section of an application's settings page. The download returns the most recently created active certificate whose end date hasn't passed, or a scheduled certificate when no active certificate exists. If no certificate is available, a `404` response is returned with the message `The application has no certificate that is not revoked.`
* CSR upload isn't available for applications managed by Kubernetes or for archived applications.
