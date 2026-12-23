---
description: >-
  This page contains the changelog entries for AM 4.12.0 and any future minor or
  patch AM 4.12.x releases.
---

# AM 4.12.x

## Gravitee Access Management 4.12.24 - December 22, 2026

<details>

<summary>Bug fixes</summary>









</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.12.23 - December 18, 2026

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


## Gravitee Access Management 4.12.22 - December 16, 2026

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


## Gravitee Access Management 4.12.21 - December 14, 2026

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


## Gravitee Access Management 4.12.20 - December 9, 2026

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


## Gravitee Access Management 4.12.19 - December 8, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Gateway no longer sends client certificate CA names in the mTLS handshake since 4.13 [#12140](https://github.com/gravitee-io/issues/issues/12140)





**Other**

* Bulk user creation (POST /users/bulk) ignores user.email.required=true [#12128](https://github.com/gravitee-io/issues/issues/12128)
* [JDBC] Expired tokens are never purged from the tokens table by the Gateway purge service [#12136](https://github.com/gravitee-io/issues/issues/12136)
* [OIDC IdP] Client Secret required and sent when Client Authentication Method is tls_client_auth [#12160](https://github.com/gravitee-io/issues/issues/12160)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.12.18 - December 4, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* MFA challenge POST never responds when "remember device" consent is sent for an already remembered device [#12143](https://github.com/gravitee-io/issues/issues/12143)





**Other**

* AM Console login fails with identity providers enforcing exact redirect_uri matching (AD FS Oct 2026 update): ?provider= query parameter in callback URI [#12100](https://github.com/gravitee-io/issues/issues/12100)
* Organization owner cannot assign the default DOMAIN_OWNER / APPLICATION_OWNER roles (403 on license_notification permissions) [#12124](https://github.com/gravitee-io/issues/issues/12124)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.12.17 - November 30, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Security domain with a / virtual host blocks path-based domains on the same hostname, depending on load order [#12088](https://github.com/gravitee-io/issues/issues/12088)
* Netty 4.2.15.Final in 4.12.24, 4.12.25 and 4.13.1 reintroduces CVE-2026-75595 [#12118](https://github.com/gravitee-io/issues/issues/12118)

</details>


## Gravitee Access Management 4.12.16 - November 25, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Gateway leaks every undeployed domain's context because the authorisation engine manager is never stopped [#12108](https://github.com/gravitee-io/issues/issues/12108)



**Other**

* Role update: checkCanGrant checks every permission in the payload instead of only the added ones [#12099](https://github.com/gravitee-io/issues/issues/12099)
* Security fixes

</details>


## Gravitee Access Management 4.12.15 - November 23, 2026

<details>

<summary>What's new !</summary>

=**What's new!**

* Avoid ZIP artifact publication

</details>


<details>

<summary>Bug fixes</summary>




**Other**

* Security fixes





</details>


## Gravitee Access Management 4.12.14 - November 20, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Security fixes
* Recovery Code factor's selection rule is never evaluated [#12063](https://github.com/gravitee-io/issues/issues/12063)
* SCIM Audit's Actor field missing [#12065](https://github.com/gravitee-io/issues/issues/12065)

</details>


## Gravitee Access Management 4.12.13 - November 16, 2026

<details>

<summary>Bug fixes</summary>









</details>


## Gravitee Access Management 4.12.12 - November 16, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Token exchange with User Binding Mappings can cause NPE with postgresdb [#11850](https://github.com/gravitee-io/issues/issues/11850)





**Other**

* [Gateway] Race condition in KryoSecureSecretsCache: concurrent reads of the same cached secret fail, domain left without certificate (empty JWKS / 503) [#11992](https://github.com/gravitee-io/issues/issues/11992)
* [AM Gateway] Support X-Forwarded-* headers for virtual host routing behind a proxy [#12006](https://github.com/gravitee-io/issues/issues/12006)
* Wildcard search does not escape special characters (Mongo and JDBC) [#12007](https://github.com/gravitee-io/issues/issues/12007)
* Loading all domain scopes exhausts the JDBC pool [#12010](https://github.com/gravitee-io/issues/issues/12010)

</details>


## Gravitee Access Management 4.12.11 - October 29, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Kafka reporter NPE on DOMAIN audits without a target [#11846](https://github.com/gravitee-io/issues/issues/11846)
* JDBC audit reporter retries an unstorable batch forever [#11853](https://github.com/gravitee-io/issues/issues/11853)
* [JDBC] Concurrent logouts duplicate user attributes rows [#11960](https://github.com/gravitee-io/issues/issues/11960)
* Deleting a domain does not delete its bot detections [#11969](https://github.com/gravitee-io/issues/issues/11969)
* Disabled Connect flow aborts loading of the remaining domain flows on gateway startup. [#11990](https://github.com/gravitee-io/issues/issues/11990)

</details>


## Gravitee Access Management 4.12.10 - October 23, 2026

<details>

<summary>Bug fixes</summary>

* This update resolves security fixes.

</details>


## Gravitee Access Management 4.12.9 - October 23, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* AM OpenAPI has duplicate tags [#10150](https://github.com/gravitee-io/issues/issues/10150)
* NPE (500) on domain, application and protected-resource lists when a scoped role carries no matching permission [#11817](https://github.com/gravitee-io/issues/issues/11817)
* Login hangs when a user has a non-string OIDC claim [#11843](https://github.com/gravitee-io/issues/issues/11843)
* Magic link email audit is built with no type and silently dropped [#11932](https://github.com/gravitee-io/issues/issues/11932)

</details>


## Gravitee Access Management 4.12.8 - October 5, 2026

<details>

<summary>What's new !</summary>

=**What's new!**

* Push artifact on Azure DevOps direcotry instead of Nexus&Artifactory

</details>


<details>

<summary>Bug fixes</summary>

**Gateway**

* MCP tool scopes lost on JDBC when gateway loads a domain [#11892](https://github.com/gravitee-io/issues/issues/11892)
* OIDC discovery never lists none in token_endpoint_auth_methods_supported [#11895](https://github.com/gravitee-io/issues/issues/11895)

**Management API**

* Scheduled purge: one invalid entry in services.purge.exclude silently purges every excluded target [#11871](https://github.com/gravitee-io/issues/issues/11871)
* Scheduled Purge: one failing sweeper silently aborts all remaining purge targets [#11872](https://github.com/gravitee-io/issues/issues/11872)

**Console**

* IMPLICIT flow is not checked [#11573](https://github.com/gravitee-io/issues/issues/11573)

**Other**

* Always hide default reporter DB credentials and invert compatibility flag [#11866](https://github.com/gravitee-io/issues/issues/11866)
* Concurrent gateway pages can be served another request's CSP script nonce [#11919](https://github.com/gravitee-io/issues/issues/11919)

</details>


## Gravitee Access Management 4.12.7 - September 18, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Token exchange with trusted-issuer User Binding omits user roles from token claims [#11790](https://github.com/gravitee-io/issues/issues/11790)
* Self-service GET changePassword redirect drops reverse-proxy path prefix, returning 404 [#11806](https://github.com/gravitee-io/issues/issues/11806)
* SCIM: a null-valued email attribute persists [#11811](https://github.com/gravitee-io/issues/issues/11811)





**Other**

* 2DBC pool cannot recover from a silent DB socket after failover, and the three settings that would help are not exposed [#11774](https://github.com/gravitee-io/issues/issues/11774)
* Support secret provider references for LDAP IdP (and other EE IdP plugins) configuration [#11809](https://github.com/gravitee-io/issues/issues/11809)
* AM 4.12.6: CIMD client cannot complete an external-IdP (social) login — social_authentication_failed / Bad client credentials [#11831](https://github.com/gravitee-io/issues/issues/11831)

</details>


## Gravitee Access Management 4.12.6 - September 3, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Cookie tracker debbuger [#11773](https://github.com/gravitee-io/issues/issues/11773)
* An application with no token endpoint authentication method set is refused when it authenticates with a client assertion [#11782](https://github.com/gravitee-io/issues/issues/11782)
* TOTP enrollment – user redirected to OTP page after incomplete enrollment [#11787](https://github.com/gravitee-io/issues/issues/11787)

**Management API**

* Console login page returns 500 when an organization social identity provider cannot build a sign-in URL [#11771](https://github.com/gravitee-io/issues/issues/11771)





</details>


## Gravitee Access Management 4.12.5 - August 25, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Create setting to disable the reporter indexes management [#11712](https://github.com/gravitee-io/issues/issues/11712)
* DefaultReporterUpgrader [#11716](https://github.com/gravitee-io/issues/issues/11716)
* Access and refresh token batch store [#11728](https://github.com/gravitee-io/issues/issues/11728)
* JettyHttpServerProbe leaks one Vert.x NetClient per health check execution since 4.12 [#11733](https://github.com/gravitee-io/issues/issues/11733)
* ClaimRequest mapping issue [#11736](https://github.com/gravitee-io/issues/issues/11736)
* msg() expressions not resolved in "From name" of the MFA Challenge email template [#11756](https://github.com/gravitee-io/issues/issues/11756)

</details>


## Gravitee Access Management 4.12.4 - August 7, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Convert trustedIssuer list as Map once the domain is Loaded to speedup the lookup [#11686](https://github.com/gravitee-io/issues/issues/11686)
* Improve Login performance [#11687](https://github.com/gravitee-io/issues/issues/11687)
* Avoid StackOverflowException during domain lookup [#11708](https://github.com/gravitee-io/issues/issues/11708)

**Management API**

* Permission keys cache problem [#11700](https://github.com/gravitee-io/issues/issues/11700)

**Console**

* Default Scopes and Allowed Scopes are not consistently saved during OpenID Client Registration configuration [#11684](https://github.com/gravitee-io/issues/issues/11684)

**Other**

* MSSQL 4.11 TokenRevocation issue [#11694](https://github.com/gravitee-io/issues/issues/11694)

</details>


## Gravitee Access Management 4.12.3 - July 30, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* User is not deleted after API deletion [#11676](https://github.com/gravitee-io/issues/issues/11676)







</details>


## Gravitee Access Management 4.12.2 - July 24, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Not closing webClient for OIDC idp [#11632](https://github.com/gravitee-io/issues/issues/11632)
* SCIM user create returns 500 on concurrent duplicate username [#11664](https://github.com/gravitee-io/issues/issues/11664)





**Other**

* VHost domain case insensitive [#11389](https://github.com/gravitee-io/issues/issues/11389)
* Cap the maxNumber of thread when Executors.newCachedThreadPool() is used [#11608](https://github.com/gravitee-io/issues/issues/11608)
* character '&' break the URLParameterUtils [#11618](https://github.com/gravitee-io/issues/issues/11618)

</details>


## Gravitee Access Management 4.12.1 - July 14, 2026

<details>

<summary>Bug fixes</summary>



**Management API**

* Application Flows are not accessible for APPLICATION_OWNER roles [#11592](https://github.com/gravitee-io/issues/issues/11592)



**Other**

* AM Management UI CrashLoopBackOff on IPv4-only EKS [#11557](https://github.com/gravitee-io/issues/issues/11557)
* Mutualize hmac and noop Certificates across domains [#11582](https://github.com/gravitee-io/issues/issues/11582)
* Partial PATCHes of login settings cause disabled settings to be disabled in subsequent updates [#11600](https://github.com/gravitee-io/issues/issues/11600)
* Improve Audit Search query [#11602](https://github.com/gravitee-io/issues/issues/11602)

</details>

