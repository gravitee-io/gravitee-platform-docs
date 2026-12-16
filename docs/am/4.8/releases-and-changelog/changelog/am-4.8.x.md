---
description: >-
  This page contains the changelog entries for AM 4.8.0 and any future minor or
  patch AM 4.8.x releases
---

# AM 4.8.x

## Gravitee Access Management 4.8.47 - December 16, 2026

<details>

<summary>Bug fixes</summary>









</details>


## Gravitee Access Management 4.8.46 - November 23, 2026

<details>

<summary>Bug fixes</summary>




**Other**

* Security fixes





</details>


## Gravitee Access Management 4.8.45 - November 20, 2026

<details>

<summary>Bug fixes</summary>




**Other**

* Security fixes





</details>


## Gravitee Access Management 4.8.44 - November 16, 2026

<details>

<summary>Bug fixes</summary>





**Other**

* Security fixes




</details>


## Gravitee Access Management 4.8.43 - October 8, 2026

<details>

<summary>Bug fixes</summary>



**Other**

* Security fixes






</details>


## Gravitee Access Management 4.8.42 - September 24, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Allow to trace WebAuthn errors from the client side (backport from 4.12, not present in 4.9, 4.10 and 4.11)


</details>


## Gravitee Access Management 4.8.41 - June 26, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* MAPI doesn't start when HTTP idp is invalid [#11561](https://github.com/gravitee-io/issues/issues/11561)

</details>


## Gravitee Access Management 4.8.40 - June 16, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* OIDC IdP error response (query string) not propagated to client redirect URI in Auth Code PKCE flow [#11499](https://github.com/gravitee-io/issues/issues/11499)

**Other**

* Search Domain doesn't work with '_' [#11508](https://github.com/gravitee-io/issues/issues/11508)
* OIDC login fails with SignatureException due to kid: "default" collision between System and Own certificates [#11509](https://github.com/gravitee-io/issues/issues/11509)
* Filter out empty scopes in auth request [#11523](https://github.com/gravitee-io/issues/issues/11523)
* Missing user.groups property in EL [#11524](https://github.com/gravitee-io/issues/issues/11524)
* Add userId/username to error SCIM response  [#11539](https://github.com/gravitee-io/issues/issues/11539)

</details>

## Gravitee Access Management 4.8.39 - June 8, 2026

<details>

<summary>Bug fixes</summary>

**Other**

* Kafka Client OAUTH not working [#11501](https://github.com/gravitee-io/issues/issues/11501)

</details>

</details>


## Gravitee Access Management 4.8.38 - June 1, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* TokenValidation should rely on the KID  [#11383](https://github.com/gravitee-io/issues/issues/11383)
* Addition of ClientId in the Gravitee AccessLog [#11471](https://github.com/gravitee-io/issues/issues/11471)







</details>


## Gravitee Access Management 4.8.37 - May 25, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* UI Crash on Device Deletion [#11446](https://github.com/gravitee-io/issues/issues/11446)

</details>


## Gravitee Access Management 4.8.36 - May 15, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* 'Master' attribute value is inconsistent when listing domains vs retrieving a specific domain [#11422](https://github.com/gravitee-io/issues/issues/11422)

</details>


## Gravitee Access Management 4.8.35 - May 13, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* SCIM PUT/PATCH switches internal flag to false [#11425](https://github.com/gravitee-io/issues/issues/11425)

</details>


## Gravitee Access Management 4.8.34 - May 12, 2026

<details>

<summary>What's new !</summary>

=**What's new!**

* UserProfile claims exentension

</details>


<details>

<summary>Bug fixes</summary>









</details>


## Gravitee Access Management 4.8.33 - May 8, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Improve CPU consumption with thousand of domain [#11411](https://github.com/gravitee-io/issues/issues/11411)
* Addition of access log for the Gateway [#11415](https://github.com/gravitee-io/issues/issues/11415)

</details>


## Gravitee Access Management 4.8.32 - May 1, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* IdP Whitelist: Domain validation is case-sensitive [#11386](https://github.com/gravitee-io/issues/issues/11386)

</details>


## Gravitee Access Management 4.8.31 - April 24, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* VHost with path "/" throws ArrayIndexOutOfBoundsException [#11358](https://github.com/gravitee-io/issues/issues/11358)
* SMTP resource implict authentication [#11372](https://github.com/gravitee-io/issues/issues/11372)

</details>


## Gravitee Access Management 4.8.30 - April 17, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* DCR-created applications are now able to inherit domain flows by default [#11271](https://github.com/gravitee-io/issues/issues/11271)

**Other**

* Resolved issue with MFA Enrollment Stuck in PENDING_ACTIVATION [#11245](https://github.com/gravitee-io/issues/issues/11245)
* User edit form now displays all custom fields within additional information [#11333](https://github.com/gravitee-io/issues/issues/11333)

**CVE**

* Remediates: CVE-2026-1605, CVE-2026-33870

</details>

## Gravitee Access Management 4.8.29 - April 9, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* EnrichAuthContext ignored when session is active [#11301](https://github.com/gravitee-io/issues/issues/11301)

**Management API**

* Improve list domain response time [#11315](https://github.com/gravitee-io/issues/issues/11315)

**Console**

* User History - event names are truncated [#11290](https://github.com/gravitee-io/issues/issues/11290)
* Re: Audit Logs - Column "Target" is truncated [#11291](https://github.com/gravitee-io/issues/issues/11291)

**Other**

* Force reset password not prompting user to reset password during login [#11298](https://github.com/gravitee-io/issues/issues/11298)
* Force ordering for application search [#11309](https://github.com/gravitee-io/issues/issues/11309)

</details>


## Gravitee Access Management 4.8.28 - April 3, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* User cannot signin due to EmailFactor issue [#11304](https://github.com/gravitee-io/issues/issues/11304)





**Other**

* Create index based on timestamp for audit logs. [#11258](https://github.com/gravitee-io/issues/issues/11258)
* Error after rollback when MFA flow exist [#11282](https://github.com/gravitee-io/issues/issues/11282)
* Optimize resource for Bulk Email management [#11283](https://github.com/gravitee-io/issues/issues/11283)

</details>


## Gravitee Access Management 4.8.27 - March 27, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Upgrade avro dependency [#11228](https://github.com/gravitee-io/issues/issues/11228)
* Improve logging of AWS HSM plugin [#11240](https://github.com/gravitee-io/issues/issues/11240)
* Limit the emailLeaseAcquiring attempt for email bulk [#11260](https://github.com/gravitee-io/issues/issues/11260)

**Management API**

* Fix API breaking change on SMTP resource update [#11244](https://github.com/gravitee-io/issues/issues/11244)


</details>


## Gravitee Access Management 4.8.26 - March 13, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Limit the number of Thread to process Bulk Email [#11213](https://github.com/gravitee-io/issues/issues/11213)

**Console**

* Audit Logs - Column "Target" is truncated [#11200](https://github.com/gravitee-io/issues/issues/11200)

**Management API**

* IDP - Incorrect status error code for PUT request [#8917](https://github.com/gravitee-io/issues/issues/8917)

**Other**

* Out of Memory Issues caused by LD_PRELOAD [#11232](https://github.com/gravitee-io/issues/issues/11232)
* JDBC: sslMode=require without sslRootCert [#11235](https://github.com/gravitee-io/issues/issues/11235)

</details>


## Gravitee Access Management 4.8.25 - February 27, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* SMTP Connection with OAuth2 Authentication [#11012](https://github.com/gravitee-io/issues/11012)

</details>


## Gravitee Access Management 4.8.24 - February 26, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Email BULK processing - context not closed properly [#11199](https://github.com/gravitee-io/issues/issues/11199)

</details>


## Gravitee Access Management 4.8.23 - February 23, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Improve reliability of email emission during SCIM Bulk [#11150](https://github.com/gravitee-io/issues/issues/11150)





**Other**

* Update Facebook IdP to latest Graph API [#11162](https://github.com/gravitee-io/issues/issues/11162)
* [DCR] Application fails to inherit Access Token validity from AM Templates [#11178](https://github.com/gravitee-io/issues/issues/11178)

</details>


## Gravitee Access Management 4.8.22 - February 16, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Manage backpressure on email service for SCIM Bulk [#11138](https://github.com/gravitee-io/issues/issues/11138)

**Management API**

* Fixed 0 value for page field in User's search response [#11125](https://github.com/gravitee-io/issues/issues/11125)

**Console**

* Event name values in the audit log filter are truncated [#11146](https://github.com/gravitee-io/issues/issues/11146)

**Other**

* Docker - SMTP - Basic Auth - Env vars in uppercase stopping emails being sent [#11089](https://github.com/gravitee-io/issues/issues/11089)

</details>


## Gravitee Access Management 4.8.21 - February 2, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* Send email asynchronously on PreRegistration  [#11106](https://github.com/gravitee-io/issues/issues/11106)
* introduced bulkMaxConcurrency settings from SCIM bulk request  [#11100](https://github.com/gravitee-io/issues/issues/11100)

</details>


## Gravitee Access Management 4.8.20 - January 29, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* DCR: Cannot Renew Client Secret [#11058](https://github.com/gravitee-io/issues/issues/11058)
* Issue with Consent Persistence after initial denial [#11066](https://github.com/gravitee-io/issues/issues/11066)
* OIDC IdP: Add support for response_mode=form_post (Azure AD long redirect issue) [#11075](https://github.com/gravitee-io/issues/issues/11075)
* OpenID - id_token flow - Cannot invoke String.indexOf%28String because "s" is null [#11079](https://github.com/gravitee-io/issues/issues/11079)
* Clean authFlowVer in the session [#11081](https://github.com/gravitee-io/issues/issues/11081)
* Add gravitee.yml placeholders and helm chart mappings for legacy purge settings [#11090](https://github.com/gravitee-io/issues/issues/11090)

</details>


## Gravitee Access Management 4.8.19 - January 19, 2026

<details>

<summary>Bug fixes</summary>

**Gateway**

* Retrieve clientID from context for AccountFactorsEndpointHandler::sendChallenge [#11023](https://github.com/gravitee-io/issues/issues/11023)





**Other**

* [Helm] Dataplane volume are missing for JDBC backend [#11008](https://github.com/gravitee-io/issues/issues/11008)
* Unable to sign in when username contains Capital [#11015](https://github.com/gravitee-io/issues/issues/11015)
* Create Index on ScopeApproval [#11020](https://github.com/gravitee-io/issues/issues/11020)
* ErrorDescription encoded in the errorHash [#11054](https://github.com/gravitee-io/issues/issues/11054)

</details>


## Gravitee Access Management 4.8.18 - January 2, 2026

<details>

<summary>Bug fixes</summary>







**Other**

* AuthenticationFlow: missing transactionId [#11033](https://github.com/gravitee-io/issues/issues/11033)
* LDAP provider role mapping no longer working [#11038](https://github.com/gravitee-io/issues/issues/11038)
* Unable to add multiple virtual hosts in Gravitee AM [#11048](https://github.com/gravitee-io/issues/issues/11048)

</details>


## Gravitee Access Management 4.8.17 - December 19, 2025

<details>

<summary>Bug fixes</summary>







**Other**

* Apply jemalloc to dockerfile for Gateway/MAPI (4.7+) [#10991](https://github.com/gravitee-io/issues/issues/10991)
* Audit logs output incorrect JSON [#11000](https://github.com/gravitee-io/issues/issues/11000)
* Introduce setting to avoid fallback on HMAC [#11018](https://github.com/gravitee-io/issues/issues/11018)
* Enhance logging in gateway consent failure handler [#11025](https://github.com/gravitee-io/issues/issues/11025)
* MFA challenge is always presented when session is expired and Remember Me cookie bypasses login [#11029](https://github.com/gravitee-io/issues/issues/11029)

</details>


## Gravitee Access Management 4.8.16 - December 10, 2025

<details>

<summary>Bug fixes</summary>







**Other**

* Specify application on User preRegistration using SCIM [#11003](https://github.com/gravitee-io/issues/issues/11003)
* Fix docker image size [#11016](https://github.com/gravitee-io/issues/issues/11016)

</details>


## Gravitee Access Management 4.8.15 - December 5, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* MFA RateLimit doesn't work when MFA Challenge policy is define at domain level [#10998](https://github.com/gravitee-io/issues/issues/10998)

**Management API**

* WebAuthn - credentials are not removed when a user is deleted [#10990](https://github.com/gravitee-io/issues/issues/10990)



**Other**

* The default helm chart currently does not reflect our suggested {{maxAcquireTime}} and {{maxCreateConnectionTime}} values. [#10983](https://github.com/gravitee-io/issues/issues/10983)
* Implement retry on HSM sign/verify [#10992](https://github.com/gravitee-io/issues/issues/10992)
* Allow implicit authentication on CloudHSM plugin [#10996](https://github.com/gravitee-io/issues/issues/10996)
* Session clean up on Registration & resetPassword confirmation [#10999](https://github.com/gravitee-io/issues/issues/10999)
* Email notification fails for Certificate expiry [#11007](https://github.com/gravitee-io/issues/issues/11007)

</details>


## Gravitee Access Management 4.8.14 - November 21, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* JSON Logging for AM Token Endpoint [#10943](https://github.com/gravitee-io/issues/issues/10943)
* Filter CLIENT_AUTHENTICATION success audit logs [#10954](https://github.com/gravitee-io/issues/issues/10954)
* translate email from name [#10958](https://github.com/gravitee-io/issues/issues/10958)
* Vertx eventLoop ThreadBlocked when HSM plugin is used [#10969](https://github.com/gravitee-io/issues/issues/10969)

**Management API**

* Error creating identities in 4.7.X [#10940](https://github.com/gravitee-io/issues/issues/10940)



**Other**

* Update docker-compose to be able to run without changes [#10972](https://github.com/gravitee-io/issues/issues/10972)
* UI broken for Endpoints when user assigned role to application [#10976](https://github.com/gravitee-io/issues/issues/10976)
* STS Client is not closed in HSM implementation [#10977](https://github.com/gravitee-io/issues/issues/10977)
* Unable to update Virtual host [#10979](https://github.com/gravitee-io/issues/issues/10979)

</details>


## Gravitee Access Management 4.8.13 - November 7, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* VertX Thread Blocked when JWKS is loaded [#10932](https://github.com/gravitee-io/issues/issues/10932)
* Upgrade Spring Data R2DBC [#10936](https://github.com/gravitee-io/issues/issues/10936)
* Improve Thread Management for RDBMS backend [#10938](https://github.com/gravitee-io/issues/issues/10938)





**Other**

* Reduce log verbosity on MFA validation failure [#10903](https://github.com/gravitee-io/issues/issues/10903)

</details>


## Gravitee Access Management 4.8.12 - October 30, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* StackOverflowError when logging out [#10928](https://github.com/gravitee-io/issues/issues/10928)



**Console**

* Unable to delete a user when the IDP has been removed [#10915](https://github.com/gravitee-io/issues/issues/10915)



</details>


## Gravitee Access Management 4.8.11 - October 24, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* Account's password is expired error when using account linking [#10851](https://github.com/gravitee-io/issues/issues/10851)
* Password policy apply to LDAP idp [#10874](https://github.com/gravitee-io/issues/issues/10874)
* Add Domain object to EL context for HTTP IDP [#10881](https://github.com/gravitee-io/issues/issues/10881)

**Management API**

* Domain deletion does not remove all entities [#10899](https://github.com/gravitee-io/issues/issues/10899)

**Console**

* Client secrets - Renew - Wording needs be altered [#10891](https://github.com/gravitee-io/issues/issues/10891)

**Other**

* Support posix groups in LDAP mappings [#10848](https://github.com/gravitee-io/issues/issues/10848)

</details>


## Gravitee Access Management 4.8.10 - October 15, 2025

<details>

<summary>Bug fixes</summary>



**Management API**

* API client Authentication Breaks after Upgrade to 4.8.8 [#10887](https://github.com/gravitee-io/issues/issues/10887)

* ApplicationClientSecretsUpgrader doesn't manage properly secret algorithms [#10887](https://github.com/gravitee-io/issues/issues/10890)


</details>


## Gravitee Access Management 4.8.9 - October 13, 2025

{% hint style="danger" %}
Version 4.8.9 is unstable. We recommend not installing this version.
{% endhint %}

<details>

<summary>Bug fixes</summary>

**Management API**

* Regression in the way DataPlanes are loaded in the MAPI [#10883](https://github.com/gravitee-io/issues/issues/10883)

**Other**

* Make datasource configurable using helm values [#10884](https://github.com/gravitee-io/issues/issues/10884)

</details>

## Gravitee Access Management 4.8.8 - October 10, 2025

{% hint style="danger" %}
Version 4.8.8 is unstable. We recommend not installing this version.
{% endhint %}

<details>

<summary>Bug fixes</summary>

**Gateway**

* France Connect V2 - Review wording of error message [#10738](https://github.com/gravitee-io/issues/issues/10738)

**Management API**

* Sanitize the redirect\_uri to avoid empty segment when cockpit try to connect on the console [#10805](https://github.com/gravitee-io/issues/issues/10805)
* Secrets for old applications can't be renewed [#10871](https://github.com/gravitee-io/issues/issues/10871)

**Other**

* Introduce common connection pool for MongoIDP [#10719](https://github.com/gravitee-io/issues/issues/10719)
* AWS HSM Certificate Plugin logs remain at DEBUG level despite global INFO configuration, and Helm chart indentation/mapping issue for extraLoggers. [#10824](https://github.com/gravitee-io/issues/issues/10824)
* Limit the batchSize on Mongo Reporter request [#10846](https://github.com/gravitee-io/issues/issues/10846)
* Add helm.sh/chart to pod template annotations [#10849](https://github.com/gravitee-io/issues/issues/10849)
* User registration completion UI widget is broken [#10865](https://github.com/gravitee-io/issues/issues/10865)
* Conversion session.timeout for helm value incorrect [#10867](https://github.com/gravitee-io/issues/issues/10867)
* Improve logging in EnrichAuthFlowPolicy [#10875](https://github.com/gravitee-io/issues/issues/10875)

</details>

## Gravitee Access Management 4.8.7 - September 26, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* Enhance idp plugin redeployment to avoid downtime [#10778](https://github.com/gravitee-io/issues/issues/10778)
* Am Is Creating Discrepancies With the Issuer Claim (`iss`) in Generated Access Tokens [#10779](https://github.com/gravitee-io/issues/issues/10779)

**Management API**

* AM Upgrader are failing with list of mongo servers [#10850](https://github.com/gravitee-io/issues/issues/10850)

</details>

## Gravitee Access Management 4.8.6 - September 18, 2025

<details>

<summary>Bug fixes</summary>

**Other**

* IDP Domain whitelist [#10790](https://github.com/gravitee-io/issues/issues/10790)
* When a kafka reporter is inherited from the organization, each domain has it own producer [#10576](https://github.com/gravitee-io/issues/issues/10576)
* Reduce the number of threads with MongoDB Backend [#10713](https://github.com/gravitee-io/issues/issues/10713)
* Deleting Organization User Fails on SQL Server Due to Invalid DELETE Syntax [#10838](https://github.com/gravitee-io/issues/issues/10838)
* Incorrect audit log file formatting [#10757](https://github.com/gravitee-io/issues/issues/10757)
* Closing LDAP connections properly [#10769](https://github.com/gravitee-io/issues/issues/10769)
* NullPointerException upon first login with password expiration [#10780](https://github.com/gravitee-io/issues/issues/10780)
* Error searching for users in the UI [#10808](https://github.com/gravitee-io/issues/issues/10808)
* Replace Bitnami Mongo [#10789](https://github.com/gravitee-io/issues/issues/10789)
* Issue AM update [#10801](https://github.com/gravitee-io/issues/issues/10801)

</details>

## Gravitee Access Management 4.8.5 - August 29, 2025

<details>

<summary>Bug fixes</summary>

**Other**

* Can't get dynamic roles for the user [#10679](https://github.com/gravitee-io/issues/issues/10679)
* LDAP connection leak [#10736](https://github.com/gravitee-io/issues/issues/10736)
* Ciba notifier custom header config [#10739](https://github.com/gravitee-io/issues/issues/10739)
* Unable to configure IDP Http Body request [#10740](https://github.com/gravitee-io/issues/issues/10740)

</details>

## Gravitee Access Management 4.8.4 - August 15, 2025

<details>

<summary>Bug fixes</summary>

**Other**

* Can't request on values containing + char using filters for searching users [#10495](https://github.com/gravitee-io/issues/issues/10495)
* Missing MAPI audits in Global kafka reporter [#10609](https://github.com/gravitee-io/issues/issues/10609)
* Group search base in LDAP Provider in UI does not reflect backend value [#10668](https://github.com/gravitee-io/issues/issues/10668)
* FreeMarker template error [#10722](https://github.com/gravitee-io/issues/issues/10722)
* Limit concurrent HSM action at gateway level [#10731](https://github.com/gravitee-io/issues/issues/10731)
* LDAP connection leak [#10736](https://github.com/gravitee-io/issues/issues/10736)

</details>

## Gravitee Access Management 4.8.3 - August 1, 2025

<details>

<summary>Bug fixes</summary>

**Gateway**

* Duplicate Key collection errors caused by the mongo Audit Reporter [#10670](https://github.com/gravitee-io/issues/issues/10670)

**Other**

* Missing indexes on Devices table [#10677](https://github.com/gravitee-io/issues/issues/10677)
* Can't get dynamic roles for the user [#10679](https://github.com/gravitee-io/issues/issues/10679)
* When an Access token is missing from the authorization endpoint and only an ID Token is returned, any token is stored in user profile [#10680](https://github.com/gravitee-io/issues/issues/10680)
* NoSuchMethodError after JwkSourceresolver update [#10696](https://github.com/gravitee-io/issues/issues/10696)
* France Connect V2 - Problem when disconnecting France Connect [#10697](https://github.com/gravitee-io/issues/issues/10697)

</details>

## Gravitee Access Management 4.8.2 - July 18, 2025

<details>

<summary>Bug fixes</summary>

**Management API**

* GET /domain/users with parameter size=0 brings back all users [#10661](https://github.com/gravitee-io/issues/issues/10661)

**Other**

* Deadlock during accessing authorization code [#10614](https://github.com/gravitee-io/issues/issues/10614)
* Intermittent remote JWK set read time out [#10669](https://github.com/gravitee-io/issues/issues/10669)
* Allow AM to receive a JWT from an IDP rather than just JSON [#10673](https://github.com/gravitee-io/issues/issues/10673)

</details>

## Gravitee Access Management 4.8.1 - July 4, 2025

<details>

<summary>What's new !</summary>

**What's new!**

* Cookie Based remember device: it is now possible to use a new DeviceIdentifier plugin based on cookie instead of fingerprint.

{% hint style="info" %}
If the page templates have been customized, it is necessary to include the JavaScript scripts related to this new plugin. For login, reset\_password, registration and registration\_confirmation, please add:

```
<script th:if="${rememberDeviceIsActive && deviceIdentifierProvider == 'CookieDeviceIdentifier'}" th:src="@{assets/js/device-type-v1.js}"></script>
<script th:if="${rememberDeviceIsActive && deviceIdentifierProvider == 'CookieDeviceIdentifier'}" th:attr="nonce=${script_inline_nonce}">
    const deviceId = "[[${cookieDeviceIdentifier}]]" ;

    $(document).ready(function () {
        $("#form").append('<input type="hidden" name="deviceId" value="' + deviceId + '"/>')
        $("#form").append('<input type="hidden" name="deviceType" value="' + retrievePlatform(window.navigator) + '"/>');
    });
</script>
```

For webauthn\_login, please add :

```
<script th:if="${rememberDeviceIsActive && deviceIdentifierProvider == 'CookieDeviceIdentifier'}" th:src="@{../assets/js/device-type-v1.js}"></script>
<script th:if="${rememberDeviceIsActive && deviceIdentifierProvider == 'CookieDeviceIdentifier'}" th:attr="nonce=${script_inline_nonce}">
    const deviceId = "[[${cookieDeviceIdentifier}]]" ;

    $(document).ready(function () {
        $("#login").append('<input type="hidden" name="deviceId" value="' + deviceId + '"/>')
        $("#login").append('<input type="hidden" name="deviceType" value="' + retrievePlatform(window.navigator) + '"/>');
    });
</script>
```

If FingerprintJS Community edition is currently used, you can use the cookie management for this plugin by enabling the new configuration option.
{% endhint %}

</details>

<details>

<summary>Bug fixes</summary>

**Gateway**

* Add token sub claim from JWT token in the TOKEN\_CREATED event [#10638](https://github.com/gravitee-io/issues/issues/10638)
* Manage Multiple AndroidKey Root CA [#10658](https://github.com/gravitee-io/issues/issues/10658)

**Management API**

* DomainOwner cannot access domain settings [#10624](https://github.com/gravitee-io/issues/issues/10624)

**Other**

* add liquibase logger in INFO by default [#10567](https://github.com/gravitee-io/issues/issues/10567)
* Improve users search queries from database in am management UI/API. [#10573](https://github.com/gravitee-io/issues/issues/10573)
* \[FC] update the sandbox urls [#10636](https://github.com/gravitee-io/issues/issues/10636)

</details>

#### Gravitee Access Management 4.8 - June 20, 2025 <a href="#gravitee-access-management-4.8" id="gravitee-access-management-4.8"></a>

<details>

<summary>What's new</summary>

Client secret improvement

An application can now be configured to accept multiple client secrets. Each secret may have an associated expiration date, and a notification system has been implemented to alert the primary domain owner of any secrets nearing expiration. Refer to the [client-secrets.md](../../guides/applications/client-secrets.md "mention") documentation for additional details.

**FranceConnect**

The [FranceConnect Identity](../../guides/identity-providers/legal-identity-providers/franceconnect.md) provider is now able to support the version 2 of the FranceConnect API.

**Support for PBKDF2**

MongoDB and JDBC identity providers now support the PBKDF2 password encoder.

**Custom SCIM property**

The `forceResetPassword` attribute is managed as a custom property on the user profile. When this attribute is set to `true`, the user is required to update their password immediately after the login phase.

```
'urn:ietf:params:scim:schemas:extension:custom:2.0:User': {
  forceResetPassword: true
},
```

**Dynamic query parameter in redirect URI**

The Dynamic Redirect URI Parameters feature in the OAuth2 flow enhances flexibility and control over redirection behavior by letting you append dynamic parameters to the final `redirect_uri`. These parameters are resolved using [Gravitee Expression Language (EL)](https://app.gitbook.com/o/8qli0UVuPJ39JJdq9ebZ/s/ySqSVpDHfKA0fNml1fVO/), which lets you insert custom logic and data into the redirect URL Refer to the [dynamic-redirect-uri-parameters.md](../../guides/auth-protocols/oauth-2.0/dynamic-redirect-uri-parameters.md "mention") documentation for additional details.

</details>

[\
](https://documentation.gravitee.io/am/releases-and-changelog/changelog)
