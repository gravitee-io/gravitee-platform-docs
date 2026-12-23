---
hidden: false
noIndex: false
description: >-
  This page contains the changelog entries for AM 4.13.0 and any future minor or
  patch AM 4.13.x releases.
---

# AM 4.13.x

## Gravitee Access Management 4.13.18 - December 22, 2026

<details>

<summary>Bug fixes</summary>









</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.13.17 - December 18, 2026

<details>

<summary>Bug fixes</summary>

**Management API**

* Saving a custom form fails with a "not allowed" message when a script contains `[(` inside a JavaScript string, such as a regular expression

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.13.16 - December 17, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* SCIM user creation without externalId fails with 409 after a Management API update clears the externalId of another user [#12186](https://github.com/gravitee-io/issues/issues/12186)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.13.15 - December 16, 2026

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


## Gravitee Access Management 4.13.14 - December 14, 2026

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


## Gravitee Access Management 4.13.12 - December 9, 2026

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


## Gravitee Access Management 4.13.11 - December 8, 2026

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


## Gravitee Access Management 4.13.10 - December 4, 2026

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


## Gravitee Access Management 4.13.9 - November 30, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Security domain with a / virtual host blocks path-based domains on the same hostname, depending on load order [#12088](https://github.com/gravitee-io/issues/issues/12088)
* Netty 4.2.15.Final in 4.12.24, 4.12.25 and 4.13.1 reintroduces CVE-2026-75595 [#12118](https://github.com/gravitee-io/issues/issues/12118)

</details>


## Gravitee Access Management 4.13.8 - November 25, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Gateway leaks every undeployed domain's context because the authorisation engine manager is never stopped [#12108](https://github.com/gravitee-io/issues/issues/12108)



**Other**

* Role update: checkCanGrant checks every permission in the payload instead of only the added ones [#12099](https://github.com/gravitee-io/issues/issues/12099)
* Security fixes


</details>


## Gravitee Access Management 4.13.7 - November 23, 2026

<details>

<summary>What's new !</summary>



</details>


<details>

<summary>Bug fixes</summary>

**Other**

* This update resolves security fixes.




</details>


## Gravitee Access Management 4.13.6 - November 20, 2026

<details>

<summary>Bug fixes</summary>

**Other**


* This update resolves security fixes.
* Recovery Code factor's selection rule is never evaluated [#12063](https://github.com/gravitee-io/issues/issues/12063)
* SCIM Audit's Actor field missing [#12065](https://github.com/gravitee-io/issues/issues/12065)

</details>


## Gravitee Access Management 4.13.5 - November 16, 2026

<details>

<summary>Bug fixes</summary>

**Other**


* This update resolves security fixes.


</details>


## Gravitee Access Management 4.13.4 - November 16, 2026

<details>

<summary>Bug fixes</summary>




**Gateway**

* Token exchange with User Binding Mappings can cause NPE with postgresdb [#11850](https://github.com/gravitee-io/issues/issues/11850)




**Other**

* [AM Gateway] Support X-Forwarded-* headers for virtual host routing behind a proxy [#12006](https://github.com/gravitee-io/issues/issues/12006)

</details>


## Gravitee Access Management 4.13.3 - November 4, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* [Gateway] Race condition in KryoSecureSecretsCache: concurrent reads of the same cached secret fail, domain left without certificate (empty JWKS / 503) [#11992](https://github.com/gravitee-io/issues/issues/11992)
* Wildcard search does not escape special characters (Mongo and JDBC) [#12007](https://github.com/gravitee-io/issues/issues/12007)
* Loading all domain scopes exhausts the JDBC pool [#12010](https://github.com/gravitee-io/issues/issues/12010)

</details>


## Gravitee Access Management 4.13.2 - October 29, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Kafka reporter NPE on DOMAIN audits without a target [#11846](https://github.com/gravitee-io/issues/issues/11846)
* JDBC audit reporter retries an unstorable batch forever [#11853](https://github.com/gravitee-io/issues/issues/11853)
* [JDBC] Concurrent logouts duplicate user attributes rows [#11960](https://github.com/gravitee-io/issues/issues/11960)
* Deleting a domain does not delete its bot detections [#11969](https://github.com/gravitee-io/issues/issues/11969)
* Disabled Connect flow aborts loading of the remaining domain flows on gateway startup. [#11990](https://github.com/gravitee-io/issues/issues/11990)

</details>


## Gravitee Access Management 4.13.1 - October 23, 2026

<details>

<summary>Bug fixes</summary>

* This update resolves security fixes.

</details>

