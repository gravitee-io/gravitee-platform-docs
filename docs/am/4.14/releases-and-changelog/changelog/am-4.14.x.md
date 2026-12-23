---
hidden: false
noIndex: false
description: >-
  This page contains the changelog entries for AM 4.14.0 and any future minor or
  patch AM 4.14.x releases.
---

# AM 4.14.x

## Gravitee Access Management 4.14.8 - December 22, 2026

<details>

<summary>Bug fixes</summary>









</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.14.7 - December 18, 2026

<details>

<summary>Bug fixes</summary>

**Management API**

* Saving a custom form fails with a "not allowed" message when a script contains `[(` inside a JavaScript string, such as a regular expression

**Other**

* SCIM user creation without externalId fails with 409 after a Management API update clears the externalId of another user [#12186](https://github.com/gravitee-io/issues/issues/12186)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.14.6 - December 16, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Resolved issue where a failed SPNEGO authentication caused a redirect loop instead of showing the login form

**Console**

* Console doesn't offer Refresh Token as an allowed actor token type for token exchange [#11967](https://github.com/gravitee-io/issues/issues/11967)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.14.5 - December 14, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Allow any loopback port in redirect_uri for native clients, USER_EMBEDDED agents and public clients with PKCE (RFC 8252 §7.3) [#12112](https://github.com/gravitee-io/issues/issues/12112)
* OpenID Connect identity provider with tls_client_auth and a Well-Known Endpoint fails to deploy on the gateway [#12163](https://github.com/gravitee-io/issues/issues/12163)

**Other**

* NullPointerException "date must not be null" on first login when password policy has expiration and user is created during scime [#12169](https://github.com/gravitee-io/issues/issues/12169)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.14.3 - December 9, 2026

<details>

<summary>Bug fixes</summary>

**Other**

* Resolved issue where ForceResetPassword was not working with HTTPProvider [#12084](https://github.com/gravitee-io/issues/issues/12084)
* Resolved issue where user authentication on MongoDB IDP was no longer working since the upgrading to version 4.12.18 [#12167](https://github.com/gravitee-io/issues/issues/12167)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.14.2 - December 8, 2026

<details>

<summary>Bug fixes</summary>



**Other**

* Bulk user creation (POST /users/bulk) ignores user.email.required=true [#12128](https://github.com/gravitee-io/issues/issues/12128)
* [JDBC] Expired tokens are never purged from the tokens table by the Gateway purge service [#12136](https://github.com/gravitee-io/issues/issues/12136)
* [OIDC IdP] Client Secret required and sent when Client Authentication Method is tls_client_auth [#12160](https://github.com/gravitee-io/issues/issues/12160)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>

## Gravitee Access Management 4.14.1 - December 4, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Gateway no longer sends client certificate CA names in the mTLS handshake since 4.13 [#12140](https://github.com/gravitee-io/issues/issues/12140)
* MFA challenge POST never responds when "remember device" consent is sent for an already remembered device [#12143](https://github.com/gravitee-io/issues/issues/12143)





**Other**

* AM Console login fails with identity providers enforcing exact redirect_uri matching (AD FS Oct 2026 update): ?provider= query parameter in callback URI [#12100](https://github.com/gravitee-io/issues/issues/12100)
* Organization owner cannot assign the default DOMAIN_OWNER / APPLICATION_OWNER roles (403 on license_notification permissions) [#12124](https://github.com/gravitee-io/issues/issues/12124)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>
