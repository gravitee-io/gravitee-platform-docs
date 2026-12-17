---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/guides/login/certificate-based-authentication
description: Certificate-based authentication verifies Access Management 4.14 users with a client certificate. Follow the steps to install the plugin and enable it.
---

# Certificate Based Authentication

## Overview

The Certificate-Based Authentication (CBA) feature extends our Access Management platform with a strong, cryptographically backed method of verifying user identity. Instead of relying on WebAuthN or one-time codes, the user presents a client certificate stored in their browser or operating system, similar in spirit to WebAuthN but based on X.509 certificates. During authentication, the platform validates the certificate’s metadata against the records stored for the user, checks expiration, and uses it as a secure proof of identity. This mechanism provides a seamless, phishing-resistant, and high-assurance login experience for users operating on managed devices or within enterprise security policies.

The CBA authentication flow relies on mTLS to present the client certificate to the Access Management system. Because this step occurs **before** HTTP request resolution, the final setup requires two distinct entry points. The following configurations are supported:

1. **Two AM Gateways** — one of them operating with `SSL_VERIFY_CLIENT` enabled.
2. **A proxy with two IP/PORT entry points** — one configured with `SSL_VERIFY_CLIENT` enabled and performing TLS termination, where the extracted certificate is forwarded to AM in a predefined HTTP header.

## Setup

### Install plugin

The enterprise **gravitee-am-authenticator-cba** must be installed in the Gateway component. Once the plugin is successfully loaded, the following log entry should appear in the server’s standard output:

```
INFO  i.g.a.g.h.v.VertxSecurityDomainHandler - 	 Authenticator cba-authenticator loaded
```

### Gateway settings

`auth.cba.jwt.state.ttl` - default is 30. Specifies the TTL (in seconds) of the state token passed between regular and mTLS-enabled hosts.

`http.ssl.certificateHeader` - Header where the peer certificate is read if there are no sslSession (default is null)

`auth.cba.trustedCallbackHosts` - A comma-separated list of hosts that the gateway accepts as the CBA login callback host. Default is empty. Use the host that users use to reach the AM login page. To match one port only, add the port to the entry, for example `auth.example.com:8443`.

The gateway accepts the callback only when its host is a virtual host of the domain, or a host in `auth.cba.trustedCallbackHosts`. If a domain has no virtual host and the list is empty, every CBA login for that domain fails with `Invalid callback URL`. At startup, the gateway logs `CBA callbacks for domain <name> will be rejected` for each such domain.

{% tabs %}
{% tab title="gravitee.yml" %}
```yaml
auth:
  cba:
    trustedCallbackHosts: auth.example.com,login.example.com
```
{% endtab %}

{% tab title="Environment variable" %}
```bash
GRAVITEE_AUTH_CBA_TRUSTEDCALLBACKHOSTS=auth.example.com,login.example.com
```
{% endtab %}

{% tab title="Helm values" %}
```yaml
gateway:
  auth:
    cba:
      trustedCallbackHosts: auth.example.com,login.example.com
```
{% endtab %}
{% endtabs %}

### Enable CBA

The CBA can be enabled in two places. For all applications in the domain:

1. Log in to AM Console
2. Go to **Settings** and select **Login** submenu option
3. In **Passwordless** section, enable **Passwordless Certificate Based Authentication** and setup **Base URL**

Or for specific application

1. Log in to AM Console
2. Go to **Applications** and select an application from the list
3. Go to **Settings** and select **Login** tab
4. Disable **Inherit configuration** option
5. In **Passwordless** section, enable **Passwordless Certificate Based Authentication** and setup **Base URL**

The CBA authentication base URL must be configured as the entrypoint where `SSL_VERIFY_CLIENT` is enabled.

## Register user's certificate

In order to register User's Certificate credential, go to

1. Log in to AM Console
2. In **Settings** go to **Users** page and select a user
3. Go to **Credentials** tab and select **Enroll Certificate** button

{% hint style="info" %}
The option is available only when CBA is enabled on Domain's level or Application's assigned to the user
{% endhint %}

The certificate can be added by selecting a file from the browser or by pasting the PEM content

{% hint style="info" %}
Within a single domain, only one certificate with a unique thumbprint is allowed.
{% endhint %}

## Sign in

In order to sign in, the Certificate must be installed in local store (browser or system)

When you visit the AM login page, the **Sign in with Certificate using mTLS** option should be visible. Selecting it redirects you to the CBA login page, where clicking **Next** sends you to the mTLS-enabled endpoint. A system dialog displaying the installed client certificates will appear. After selecting and presenting a valid certificate, the user is successfully authenticated.

### Customize the CBA login page

The `cba_login` template renders the CBA login page. The login form must send a CSRF token. If you customize the template, keep this field inside the form:

```html
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
```

If the field is missing, the gateway rejects the login and shows `Your session expired, please try again.`

## Caveats

* AM checks only certificate's **subjectDN**, **issuerDN** and **serialNumber**.
* AM verifies the expiration date of presented certificate during the mTLS connection process.
