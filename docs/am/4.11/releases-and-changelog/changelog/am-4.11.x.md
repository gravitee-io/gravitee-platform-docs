---
description: >-
  This page contains the changelog entries for AM 4.11.0 and any future minor or
  patch AM 4.11.x releases.
---

# AM 4.11.x

## Gravitee Access Management 4.11.34 - December 22, 2026

<details>

<summary>Bug fixes</summary>









</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.11.33 - December 18, 2026

<details>

<summary>Bug fixes</summary>

**Management API**

* Saving a custom form fails with a "not allowed" message when a script contains `[(` inside a JavaScript string, such as a regular expression

**Other**

* SCIM user creation without externalId fails with 409 after a Management API update clears the externalId of another user [#12186](https://github.com/gravitee-io/issues/issues/12186)
* FranceConnect V2 identity provider fails to deploy on AM 4.11 [#12191](https://github.com/gravitee-io/issues/issues/12191)

</details>

<details>

<summary>Security</summary>

* Security Improvements

</details>


## Gravitee Access Management 4.11.32 - December 16, 2026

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


## Gravitee Access Management 4.11.31 - December 14, 2026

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


## Gravitee Access Management 4.11.30 - December 9, 2026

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


## Gravitee Access Management 4.11.29 - December 8, 2026

<details>

<summary>Breaking changes</summary>

* The SAML 2.0 identity provider checks the status, the destination, the recipient, and the audience of the SAML response. The maximum date validation tolerance is 300 seconds. For the required actions, see [Breaking Changes for Access Management](../../getting-started/install-and-upgrade-guides/breaking-changes-for-access-management.md).

</details>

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


## Gravitee Access Management 4.11.28 - December 4, 2026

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


## Gravitee Access Management 4.11.27 - November 30, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Security domain with a / virtual host blocks path-based domains on the same hostname, depending on load order [#12088](https://github.com/gravitee-io/issues/issues/12088)

</details>


## Gravitee Access Management 4.11.26 - November 25, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Gateway leaks every undeployed domain's context because the authorisation engine manager is never stopped [#12108](https://github.com/gravitee-io/issues/issues/12108)



**Other**

* Role update: checkCanGrant checks every permission in the payload instead of only the added ones [#12099](https://github.com/gravitee-io/issues/issues/12099)
* Security fixes

</details>


## Gravitee Access Management 4.11.25 - November 23, 2026

<details>

<summary>Bug fixes</summary>




**Other**

* Security fixes





</details>


## Gravitee Access Management 4.11.24 - November 20, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Security fixes
* Recovery Code factor's selection rule is never evaluated [#12063](https://github.com/gravitee-io/issues/issues/12063)
* SCIM Audit's Actor field missing [#12065](https://github.com/gravitee-io/issues/issues/12065)

</details>


## Gravitee Access Management 4.11.23 - November 16, 2026

<details>

<summary>Bug fixes</summary>



**Other**

* Security fixes






</details>


## Gravitee Access Management 4.11.22 - November 16, 2026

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


## Gravitee Access Management 4.11.21 - October 29, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Kafka reporter NPE on DOMAIN audits without a target [#11846](https://github.com/gravitee-io/issues/issues/11846)
* JDBC audit reporter retries an unstorable batch forever [#11853](https://github.com/gravitee-io/issues/issues/11853)
* [JDBC] Concurrent logouts duplicate user attributes rows [#11960](https://github.com/gravitee-io/issues/issues/11960)
* Deleting a domain does not delete its bot detections [#11969](https://github.com/gravitee-io/issues/issues/11969)
* Disabled Connect flow aborts loading of the remaining domain flows on gateway startup. [#11990](https://github.com/gravitee-io/issues/issues/11990)

</details>


## Gravitee Access Management 4.11.20 - October 23, 2026

<details>

<summary>Bug fixes</summary>

* This update resolves security fixes.

</details>


## Gravitee Access Management 4.11.19 - October 23, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* AM OpenAPI has duplicate tags [#10150](https://github.com/gravitee-io/issues/issues/10150)
* NPE (500) on domain, application and protected-resource lists when a scoped role carries no matching permission [#11817](https://github.com/gravitee-io/issues/issues/11817)
* Login hangs when a user has a non-string OIDC claim [#11843](https://github.com/gravitee-io/issues/issues/11843)
* Magic link email audit is built with no type and silently dropped [#11932](https://github.com/gravitee-io/issues/issues/11932)

</details>


## Gravitee Access Management 4.11.18 - October 5, 2026

<details>

<summary>What's new !</summary>

=**What's new!**

* Push artifact on Azure DevOps direcotry instead of Nexus&Artifactory

</details>


<details>

<summary>Bug fixes</summary>

**Gateway**

* Gravitee Access Manager: RFC 7523 Token Exchange with at+jwt Type Not Supported [#11578](https://github.com/gravitee-io/issues/issues/11578)
* MCP tool scopes lost on JDBC when gateway loads a domain [#11892](https://github.com/gravitee-io/issues/issues/11892)
* OIDC discovery never lists none in token_endpoint_auth_methods_supported [#11895](https://github.com/gravitee-io/issues/issues/11895)

**Management API**

* Scheduled purge: one invalid entry in services.purge.exclude silently purges every excluded target [#11871](https://github.com/gravitee-io/issues/issues/11871)
* Scheduled Purge: one failing sweeper silently aborts all remaining purge targets [#11872](https://github.com/gravitee-io/issues/issues/11872)

**Console**

* IMPLICIT flow is not checked [#11573](https://github.com/gravitee-io/issues/issues/11573)

**Other**

* User search very slow in the web console [#11837](https://github.com/gravitee-io/issues/issues/11837)
* Always hide default reporter DB credentials and invert compatibility flag [#11866](https://github.com/gravitee-io/issues/issues/11866)
* User History audit list hides outcome.message unless the caller has ORGANIZATION_AUDIT[READ] [#11881](https://github.com/gravitee-io/issues/issues/11881)
* Scope User Consent Lookups  [#11896](https://github.com/gravitee-io/issues/issues/11896)
* Risk assessment device lookup scans all devices of a domain on every login for users coming from an external identity provider (MongoDB) [#11907](https://github.com/gravitee-io/issues/issues/11907)
* Concurrent gateway pages can be served another request's CSP script nonce [#11919](https://github.com/gravitee-io/issues/issues/11919)

</details>


## Gravitee Access Management 4.11.17 - September 18, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Token exchange with trusted-issuer User Binding omits user roles from token claims [#11790](https://github.com/gravitee-io/issues/issues/11790)
* Self-service GET changePassword redirect drops reverse-proxy path prefix, returning 404 [#11806](https://github.com/gravitee-io/issues/issues/11806)
* SCIM: a null-valued email attribute persists [#11811](https://github.com/gravitee-io/issues/issues/11811)





**Other**

* 2DBC pool cannot recover from a silent DB socket after failover, and the three settings that would help are not exposed [#11774](https://github.com/gravitee-io/issues/issues/11774)
* Support secret provider references for LDAP IdP (and other EE IdP plugins) configuration [#11809](https://github.com/gravitee-io/issues/issues/11809)

</details>


## Gravitee Access Management 4.11.16 - September 3, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Cookie tracker debbuger [#11773](https://github.com/gravitee-io/issues/issues/11773)
* An application with no token endpoint authentication method set is refused when it authenticates with a client assertion [#11782](https://github.com/gravitee-io/issues/issues/11782)
* TOTP enrollment – user redirected to OTP page after incomplete enrollment [#11787](https://github.com/gravitee-io/issues/issues/11787)

**Management API**

* Console login page returns 500 when an organization social identity provider cannot build a sign-in URL [#11771](https://github.com/gravitee-io/issues/issues/11771)





</details>


## Gravitee Access Management 4.11.15 - August 25, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Create setting to disable the reporter indexes management [#11712](https://github.com/gravitee-io/issues/issues/11712)
* DefaultReporterUpgrader [#11716](https://github.com/gravitee-io/issues/issues/11716)
* Access and refresh token batch store [#11728](https://github.com/gravitee-io/issues/issues/11728)
* ClaimRequest mapping issue [#11736](https://github.com/gravitee-io/issues/issues/11736)
* msg() expressions not resolved in "From name" of the MFA Challenge email template [#11756](https://github.com/gravitee-io/issues/issues/11756)

</details>


## Gravitee Access Management 4.11.14 - August 6, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Convert trustedIssuer list as Map once the domain is Loaded to speedup the lookup [#11686](https://github.com/gravitee-io/issues/issues/11686)
* Improve Login performance [#11687](https://github.com/gravitee-io/issues/issues/11687)

**Management API**

* Permission keys cache problem [#11700](https://github.com/gravitee-io/issues/issues/11700)

**Console**

* Default Scopes and Allowed Scopes are not consistently saved during OpenID Client Registration configuration [#11684](https://github.com/gravitee-io/issues/issues/11684)

**Other**

* MSSQL 4.11 TokenRevocation issue [#11694](https://github.com/gravitee-io/issues/issues/11694)

</details>


## Gravitee Access Management 4.11.13 - July 30, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* User is not deleted after API deletion [#11676](https://github.com/gravitee-io/issues/issues/11676)







</details>


## Gravitee Access Management 4.11.12 - July 24, 2026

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


## Gravitee Access Management 4.11.11 - July 13, 2026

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


## Gravitee Access Management 4.11.10 - June 26, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* User search error trying to use equality filters SCIM 2.0 query syntax (filterCriteriaParser) [#11564](https://github.com/gravitee-io/issues/issues/11564)

</details>


## Gravitee Access Management 4.11.9 - June 19, 2026

<details>

<summary>Bug fixes</summary>



**Management API**

* Reduce impact of Audit retention  [#11458](https://github.com/gravitee-io/issues/issues/11458)
* Audit logs purge does not respect the retention period limit [#11534](https://github.com/gravitee-io/issues/issues/11534)



**Other**

* Domain can't be deleted when it has fallback certificate assigned [#11519](https://github.com/gravitee-io/issues/issues/11519)

</details>


## Gravitee Access Management 4.11.8 - June 16, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* OIDC IdP error response (query string) not propagated to client redirect URI in Auth Code PKCE flow [#11499](https://github.com/gravitee-io/issues/issues/11499)

**Other**

* Search Domain doesn't work with '_' [#11508](https://github.com/gravitee-io/issues/issues/11508)
* OIDC login fails with SignatureException due to kid: "default" collision between System and Own certificates [#11509](https://github.com/gravitee-io/issues/issues/11509)
* `policy-am-enrich-auth-flow` silently skips [#11521](https://github.com/gravitee-io/issues/issues/11521)
* Filter out empty scopes in auth request [#11523](https://github.com/gravitee-io/issues/issues/11523)
* Missing user.groups property in EL [#11524](https://github.com/gravitee-io/issues/issues/11524)
* Add userId/username to error SCIM response  [#11539](https://github.com/gravitee-io/issues/issues/11539)
* Extension Grant is not managing PS256 [#11542](https://github.com/gravitee-io/issues/issues/11542)

</details>

## Gravitee Access Management 4.11.7 - June 8, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Parameterized scope are not properly managed during TokenExchange [#11448](https://github.com/gravitee-io/issues/issues/11448)
* Request-object signature pre-check NPE [#11486](https://github.com/gravitee-io/issues/issues/11486)

**Other**

* Kafka Client OAUTH not working [#11501](https://github.com/gravitee-io/issues/issues/11501)

</details>


## Gravitee Access Management 4.11.6 - June 1, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* TokenValidation should rely on the KID  [#11383](https://github.com/gravitee-io/issues/issues/11383)
* Revert KID initialization using cert alias [#11442](https://github.com/gravitee-io/issues/issues/11442)
* Addition of ClientId in the Gravitee AccessLog [#11471](https://github.com/gravitee-io/issues/issues/11471)







</details>


## Gravitee Access Management 4.11.5 - May 25, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Sync delay between GW when using DCR [#11443](https://github.com/gravitee-io/issues/issues/11443)
* UI Crash on Device Deletion [#11446](https://github.com/gravitee-io/issues/issues/11446)

</details>


## Gravitee Access Management 4.11.4 - May 15, 2026

<details>

<summary>What's new !</summary>

=**What's new!**

* UserProfile claims extension

</details>


<details>

<summary>Bug fixes</summary>







**Other**

* User profile not accessible in the context during token exchange [#11317](https://github.com/gravitee-io/issues/issues/11317)
* Improve CPU consumption with thousand of domain [#11411](https://github.com/gravitee-io/issues/issues/11411)
* Addition of access log for the Gateway [#11415](https://github.com/gravitee-io/issues/issues/11415)
* 'Master' attribute value is inconsistent when listing domains vs retrieving a specific domain [#11422](https://github.com/gravitee-io/issues/issues/11422)
* SCIM PUT/PATCH switches internal flag to false [#11425](https://github.com/gravitee-io/issues/issues/11425)
* JWT tokens are invalid with multiple values in the aud claim [#11427](https://github.com/gravitee-io/issues/issues/11427)

</details>


## Gravitee Access Management 4.11.3 - May 1, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* MFA : Sent verification code to active/enrolled factor [#11318](https://github.com/gravitee-io/issues/issues/11318)
* VHost with path "/" throws ArrayIndexOutOfBoundsException [#11358](https://github.com/gravitee-io/issues/issues/11358)
* SMTP resource implict authentication [#11372](https://github.com/gravitee-io/issues/issues/11372)
* IdP Whitelist: Domain validation is case-sensitive [#11386](https://github.com/gravitee-io/issues/issues/11386)

</details>


## Gravitee Access Management 4.11.2 - April 17, 2026

<details>

<summary>Bug fixes</summary>

**Audit Viewer**

* Audit log for TOKEN_REVOKED now correctly displays user profile name, when the user profile is disabled

**Gateway**

* DCR-created applications are now able to inherit domain flows by default [#11271](https://github.com/gravitee-io/issues/issues/11271)

**Other**

* Resolved issue with MFA Enrollment Stuck in PENDING_ACTIVATION [#11245](https://github.com/gravitee-io/issues/issues/11245)
* User edit form now displays all custom fields within additional information [#11333](https://github.com/gravitee-io/issues/issues/11333)

**CVE**
 
* Remediates: CVE-2026-1605, CVE-2026-33870

</details>

## Gravitee Access Management 4.11.1 - April 9, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* EnrichAuthContext ignored when session is active [#11301](https://github.com/gravitee-io/issues/issues/11301)

**Management API**

* Improve list domain response time [#11315](https://github.com/gravitee-io/issues/issues/11315)

**Console**

* User History - event names are truncated [#11290](https://github.com/gravitee-io/issues/issues/11290)
* Audit Logs - Column "Target" is truncated [#11291](https://github.com/gravitee-io/issues/issues/11291)

**Other**

* Force reset password not prompting user to reset password during login [#11298](https://github.com/gravitee-io/issues/issues/11298)
* Force ordering for application search [#11309](https://github.com/gravitee-io/issues/issues/11309)

</details>


#### Gravitee Access Management 4.11 - April 3, 2026 <a href="#gravitee-access-management-4.11" id="gravitee-access-management-4.11"></a>

<details>

<summary><strong>What's new</strong></summary>

**Magic Link Authentication**

Magic Link Authentication enables passwordless login by sending time-limited, JWT-based authentication links via email.

**Certificate fallback**

Domain-level certificate fallback prevents authentication failures by automatically using a backup certificate when an application's configured certificate can't load.

**SAML IdentityProvider plugin**

SAML 2.0 identity provider can be initialized by providing metadata in one of following ways:\
Metadata URL, Metadata File.

**Protected Resources improvements**

Protected Resources support full OAuth 2.0 client lifecycle management with multiple client secrets, certificate-based auth, and RFC 8693 token exchange audience resolution.

**OAuth 2.0 Token Exchange (RFC 8693)**

OAuth 2.0 Token Exchange (RFC 8693) enables clients to exchange security tokens for impersonation and delegation scenarios with configurable scope handling and trusted external JWT issuers.

**JWKS Resolver**

A new JWKS resolver implementation has been introduce to rely on the httpClient settings defined in the gravitee.yaml.&#x20;

**Audits Retention**

To simplify operations, we are moving away from manual "Time to Live" (TTL) management by the Platform Team. A new Purge Service is now available via the Management API to automate the deletion of audit logs.

{% hint style="warning" %}
_This capability is currently optional and disabled by default in 4.11. It will be enabled by default starting with version 4.12._
{% endhint %}

</details>

<details>

<summary><strong>Deprecation Notice</strong></summary>

AM 4.12 will be the last release to support application-level password policies. This feature, deprecated since v4.4.0, will be strictly removed in upcoming versions. Please ensure your security settings are migrated to the supported policy levels.

AM 4.12 will be the last release to support the `openid` scope client\_credentials flow. This is effectively the case since AM 4.3.0 but a setting has been introduced to keep this behavior for backward compatibility. This settings will be removed.

</details>

<details>

<summary><strong>Breaking Changes</strong></summary>

When an application sign a token, HMAC signature is not used as fallback mechanism anymore if the application certificate is not available. &#x20;

</details>
