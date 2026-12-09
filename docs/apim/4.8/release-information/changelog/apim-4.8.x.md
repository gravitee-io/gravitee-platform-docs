---
description: Documentation about apim 4.8.x in the context of APIs.
---

# APIM 4.8.x
 
## Gravitee API Management 4.8.37 - November 20, 2026

 
## Gravitee API Management 4.8.36 - November 20, 2026

 
## Gravitee API Management 4.8.35 - November 2, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.8.34 - October 23, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.8.33 - October 14, 2026

 
## Gravitee API Management 4.8.32 - July 1, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway requestTimeout ignored in helm charts [#11500](https://github.com/gravitee-io/issues/issues/11500)

**Console**

* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)

**Other**

* Long version number breaks the layout in the Developer Portal [#11364](https://github.com/gravitee-io/issues/issues/11364)
* Traffic shadowing does not work with failover for v2 APIs [#11477](https://github.com/gravitee-io/issues/issues/11477)

</details>


 
## Gravitee API Management 4.8.31 - June 24, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Debug mode selects SaaS gateway instead of hybrid gateway when API has a sharding tag [#11533](https://github.com/gravitee-io/issues/issues/11533)

**Other**

* Dynamic Routing redirect rules broken  [#11571](https://github.com/gravitee-io/issues/issues/11571)

</details>


 
## Gravitee API Management 4.8.30 - June 20, 2026

{% hint style="warning" %}
There are known issues with the flows in this version of APIM. Do not upgrade to this version of APIM. Upgrade to the next available version of APIM. We are investigating the issue.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Produce OpenTelemetry server spans [#11046](https://github.com/gravitee-io/issues/issues/11046)

**Console**

* Use default scopes for OpenID Connect identity providers [#11322](https://github.com/gravitee-io/issues/issues/11322)
* Account settings - Problem updating avatar [#11538](https://github.com/gravitee-io/issues/issues/11538)

**Other**

* NGINX error on response when using Assing Content on Request [#11483](https://github.com/gravitee-io/issues/issues/11483)
* APIM 4.11  – Developer Portal – Documentation Display Issue [#11496](https://github.com/gravitee-io/issues/issues/11496)
* A single log entry with a malformed @timestamp breaks the entire logs page (HTTP 500) [#11529](https://github.com/gravitee-io/issues/issues/11529)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Events are not filtered in Global Analytics graphs [#11520](https://github.com/gravitee-io/issues/issues/11520)

**Other**

* API export silently returns empty file when serialization fails [#11320](https://github.com/gravitee-io/issues/issues/11320)

</details>


 
## Gravitee API Management 4.8.29 - June 8, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[Kafka Topic Mapping policy] OffsetFetch fails with UNKNOWN_SERVER_ERROR when client requests offsets for all topics of a group [#11495](https://github.com/gravitee-io/issues/issues/11495)

**Management API**

* MCP Tool Generation – Nullable field handling in generated inputSchema (OpenAPI import) [#11340](https://github.com/gravitee-io/issues/issues/11340)
* API rollback of undeployed changes leaves API in "out of sync" state [#11459](https://github.com/gravitee-io/issues/issues/11459)
* V4 _import/crd create path ignores flowExecution and persists defaults (mode=default, matchRequired=false) [#11476](https://github.com/gravitee-io/issues/issues/11476)
* v4 HTTP Proxy API — null pathOperator in flow HTTP selector causes 500 NPE instead of 400 [#11491](https://github.com/gravitee-io/issues/issues/11491)
* Group error when updating V2 API settings after upgrade to 4.11.9, 4.10.16, 4.9.21 or 4.8.28 [#11510](https://github.com/gravitee-io/issues/issues/11510)

**Console**

* Platform alert API filter dropdown fails to load any APIs (v2 or v4) in v4.8.8 [#11466](https://github.com/gravitee-io/issues/issues/11466)
* Documentation - Swagger viewing issue  [#11485](https://github.com/gravitee-io/issues/issues/11485)

**Other**

* Allow default role mapping through API V2 group endpoint [#11300](https://github.com/gravitee-io/issues/issues/11300)
* Token type validation disabled still rejects tokens with typ: JWS due to restrictive Nimbus default verifier [#11380](https://github.com/gravitee-io/issues/issues/11380)

</details>

<details>

<summary>Improvements</summary>

**Other**

* HTTP Callout Policy "Request body" needs to support multi-line UI. [#11504](https://github.com/gravitee-io/issues/issues/11504)

</details>


 
## Gravitee API Management 4.8.28 - June 1, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway primary stays unhealthy after restart when distributed sync is enabled [#11468](https://github.com/gravitee-io/issues/issues/11468)
* Gateway sync can hang indefinitely on slow bridge responses (no per-request timeout) [#11469](https://github.com/gravitee-io/issues/issues/11469)

**Management API**

* mAPI v2 doesn't accept group names [#11351](https://github.com/gravitee-io/issues/issues/11351)

**Console**

* Audit Log event type filter in the APIM Console does not populate v4 APIs [#11429](https://github.com/gravitee-io/issues/issues/11429)
* API v2 Logging configuration - Problem when using a combination of criteria in the EL expression  [#11472](https://github.com/gravitee-io/issues/issues/11472)

**Other**

* Setting Redoc viewer as default does not apply for v4 API documents [#11188](https://github.com/gravitee-io/issues/issues/11188)
* Webhook notification configuration error [#11408](https://github.com/gravitee-io/issues/issues/11408)
* Can't change group permission on API [#11449](https://github.com/gravitee-io/issues/issues/11449)
* Scrolling issue in the API Management UI [#11465](https://github.com/gravitee-io/issues/issues/11465)
* deadlocked on lock resources with another process errors [#11475](https://github.com/gravitee-io/issues/issues/11475)

</details>

<details>

<summary>Improvements</summary>

**Console**

* DCR configuration UI: clarify {#client_id} placeholder and fix example renew secret endpoint [#11430](https://github.com/gravitee-io/issues/issues/11430)

</details>


 
## Gravitee API Management 4.8.27 - May 19, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Health Check endpoint doesn't execute [#11394](https://github.com/gravitee-io/issues/issues/11394)

**Management API**

* Validation of duplicated context paths does not check secondary context paths [#11409](https://github.com/gravitee-io/issues/issues/11409)
* Shared API key renewal persists new key with environmentId=null [#11439](https://github.com/gravitee-io/issues/issues/11439)

**Console**

* Deprecated plans missing from Policy Studio for v4 APIs [#11399](https://github.com/gravitee-io/issues/issues/11399)
* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)

**Portal**

* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)
* Error 500 when trying to filter logs in the developer portal [#11405](https://github.com/gravitee-io/issues/issues/11405)

</details>


 
## Gravitee API Management 4.8.26 - May 7, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Access control references to deleted groups prevents promotions [#11334](https://github.com/gravitee-io/issues/issues/11334)
* Global policies deleted [#11390](https://github.com/gravitee-io/issues/issues/11390)
* Exposed Entrypoints bug when using sharding tags and virtual host [#11395](https://github.com/gravitee-io/issues/issues/11395)
* Unable to connect to console anymore [#11406](https://github.com/gravitee-io/issues/issues/11406)

**Other**

* Not possible to use EL for Solace Topics  [#11261](https://github.com/gravitee-io/issues/issues/11261)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Support PNA on the gateway [#11252](https://github.com/gravitee-io/issues/issues/11252)

</details>


 
## Gravitee API Management 4.8.25 - May 1, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Creating a subscription on an api key plan results on two api keys generation [#11347](https://github.com/gravitee-io/issues/issues/11347)

**Console**

* API members with Member Read and Definition Update permissions can modify group access [#11259](https://github.com/gravitee-io/issues/issues/11259)
* Re: Search user api wrong result when paginated [#11311](https://github.com/gravitee-io/issues/issues/11311)
* Roles permissions are in-consistent.  [#11324](https://github.com/gravitee-io/issues/issues/11324)

**Other**

* Consuming Kafka tombstone messages causes NullPointerException [#11353](https://github.com/gravitee-io/issues/issues/11353)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Some warnings displayed after upgrade to v 4.7.x [#10862](https://github.com/gravitee-io/issues/issues/10862)

**Management API**

* Some warnings displayed after upgrade to v 4.7.x [#10862](https://github.com/gravitee-io/issues/issues/10862)
* Include API metadata in the same endpoint response as the rest of the API data [#10971](https://github.com/gravitee-io/issues/issues/10971)

**Other**

* Add opt-in URL path normalization to the Resource Filtering policy [#11337](https://github.com/gravitee-io/issues/issues/11337)

</details>


 
## Gravitee API Management 4.8.24 - April 17, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Prometheus scraping error: scrape request times out [#11036](https://github.com/gravitee-io/issues/issues/11036)
* Groovy policy at ORG level throws exception when modifying response status code [#11293](https://github.com/gravitee-io/issues/issues/11293)
* Data masking policy masks the whole payload [#11303](https://github.com/gravitee-io/issues/issues/11303)
* Gateway ConcurrentModificationException during request dispatch [#11312](https://github.com/gravitee-io/issues/issues/11312)
* gravitee-resource-cache-redis leaks LettuceConnectionFactory on every API redeploy [#11314](https://github.com/gravitee-io/issues/issues/11314)
* Dictionaries not available in v2 API resource configuration [#11346](https://github.com/gravitee-io/issues/issues/11346)

**Management API**

* Unable to import path mapping from swagger document [#10806](https://github.com/gravitee-io/issues/issues/10806)
* Unable to resend or retrigger expired sign-up confirmation links [#11295](https://github.com/gravitee-io/issues/issues/11295)
* API logs are not displayed when multiple status filters are used [#11305](https://github.com/gravitee-io/issues/issues/11305)
* Error when deleting an API with pages [#11308](https://github.com/gravitee-io/issues/issues/11308)

**Console**

* Unable to reset the password [#11289](https://github.com/gravitee-io/issues/issues/11289)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Update IP Filtering policy documentation [#11251](https://github.com/gravitee-io/issues/issues/11251)

</details>


 
## Gravitee API Management 4.8.23 - March 27, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* SSL enforcement policy will return a 403 if if the SSL connection is terminated at the ingress level [#11234](https://github.com/gravitee-io/issues/issues/11234)
* Dynamic dictionary not deployed when environment is not the default one [#11236](https://github.com/gravitee-io/issues/issues/11236)
* JWT plans can only have one subscription transfer [#11246](https://github.com/gravitee-io/issues/issues/11246)
* Duplicate traceparent header [#11248](https://github.com/gravitee-io/issues/issues/11248)
* The Health Check of the API V4 is not working as expected with tenant [#11275](https://github.com/gravitee-io/issues/issues/11275)

**Management API**

* Promotion Button in UI Yields Parsing Error [#11277](https://github.com/gravitee-io/issues/issues/11277)

**Console**

* Missing fields when creating an alert [#10802](https://github.com/gravitee-io/issues/issues/10802)
* Not able search/filter logs by path [#11255](https://github.com/gravitee-io/issues/issues/11255)

**Other**

* Bootstrap URL for Kafka DLQ endpoint does not support Expression Language [#10906](https://github.com/gravitee-io/issues/issues/10906)
* Application menu not showing up on first login [#10951](https://github.com/gravitee-io/issues/issues/10951)
* Promotion request is not found in Audit of the target environment. [#11065](https://github.com/gravitee-io/issues/issues/11065)
* json-validation policy error key [#11152](https://github.com/gravitee-io/issues/issues/11152)
* Agent Mesh - Generate Tools from OpenAPI [#11165](https://github.com/gravitee-io/issues/issues/11165)
* \[V4 Emulation] IllegalStateException: HTTP/2 streams failing due to missing Content-Length validation [#11191](https://github.com/gravitee-io/issues/issues/11191)
* OpenAPI Specification Validation Policy - Validation errors [#11223](https://github.com/gravitee-io/issues/issues/11223)
* MCP Tool Generation: Operation descriptions and business rules are missing from generated tools [#11226](https://github.com/gravitee-io/issues/issues/11226)
* Detaching an API looses API context after confirmation [#11239](https://github.com/gravitee-io/issues/issues/11239)
* Kafka gateways is throwing recurrent "Thread blocked" errors [#11242](https://github.com/gravitee-io/issues/issues/11242)
* OAuth2 token acquisition failure is silently swallowed [#11250](https://github.com/gravitee-io/issues/issues/11250)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Api Categories exported by IDs instead of names [#10944](https://github.com/gravitee-io/issues/issues/10944)
* \[gravitee-policy-aws-lambda] Unexpected Retry and Duplicate Invocation of AWS Lambda via Gravitee API Gateway [#11096](https://github.com/gravitee-io/issues/issues/11096)
* "Thread blocked" error received when invalid creadentials set for Elastic Search [#11184](https://github.com/gravitee-io/issues/issues/11184)
* Support client_secret_basic authentication for OAuth2 token endpoint [#11249](https://github.com/gravitee-io/issues/issues/11249)

</details>


 
## Gravitee API Management 4.8.22 - March 12, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* User Attributes Not Resolved in Mail Templates [#11207](https://github.com/gravitee-io/issues/issues/11207)

**Console**

* Broken 'Open log settings' link in V4 Protocol Mediation API log details [#11167](https://github.com/gravitee-io/issues/issues/11167)
* Custom statistics on the User-Agent [#11203](https://github.com/gravitee-io/issues/issues/11203)

**Portal**

* Button "back to category" disappears in dev portal [#11204](https://github.com/gravitee-io/issues/issues/11204)
* Ui bug in developer portal [#11214](https://github.com/gravitee-io/issues/issues/11214)

**Other**

* Kafka OAUTHBEARER reconnection not triggered by the Kafka Client with JWT Plan [#10491](https://github.com/gravitee-io/issues/issues/10491)
* 404 (Not Found) requests not visible in Console Analytics despite correct configuration [#11014](https://github.com/gravitee-io/issues/issues/11014)
* JSON Web Token policy always returns fails to validate token [#11233](https://github.com/gravitee-io/issues/issues/11233)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Intermittent 500 Error during API Creation: primaryOwner.notFound [#11229](https://github.com/gravitee-io/issues/issues/11229)

</details>


 
## Gravitee API Management 4.8.21 - February 27, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Failover retries leak endpoint query parameters across attempts in HTTP proxy connector [#11164](https://github.com/gravitee-io/issues/issues/11164)
* Gateway cannot auto-recover if Elasticsearch goes down and then comes back online [#11176](https://github.com/gravitee-io/issues/issues/11176)

**Management API**

* The mAPI is unreachable when a connection cannot be made to Cloud [#10307](https://github.com/gravitee-io/issues/issues/10307)
* Automatic cleanup failure in commands table due to missing expired_at values [#11136](https://github.com/gravitee-io/issues/issues/11136)

**Console**

* \[UI Bug] LDAP Resource "User search base" field auto-populates with default value on edit [#11072](https://github.com/gravitee-io/issues/issues/11072)

**Portal**

* API Catalog API Visibility [#11155](https://github.com/gravitee-io/issues/issues/11155)

**Other**

* Promotion requests accepted from the main dashboard are not auto refreshed [#11062](https://github.com/gravitee-io/issues/issues/11062)
* 500 Internal Error against the Tasks endpoint [#11208](https://github.com/gravitee-io/issues/issues/11208)

</details>

<details>

<summary>Improvements</summary>

**Console**

* API Mgmt Management Console task list takes too long to load [#11049](https://github.com/gravitee-io/issues/issues/11049)

**Other**
* OpenAPI Validation Policy fails with OAS 3.1 discriminator schemas [#10763](https://github.com/gravitee-io/issues/issues/10763)

</details>


 
## Gravitee API Management 4.8.20 - February 13, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[Protocol Mediation] subscription is not available in EL during PUBLISH and SUBSCRIBE phase [#11101](https://github.com/gravitee-io/issues/issues/11101)
* Error 503 and Thread Blocked from weighted_round_robin  [#11132](https://github.com/gravitee-io/issues/issues/11132)

**Management API**

* Multiple PRIMARY_OWNERs after "Transfer Ownership" [#11045](https://github.com/gravitee-io/issues/issues/11045)

**Other**

* \[Kafka Gateway] Bad ApiVersions when gateway doesn't supports the min version of an api key [#11118](https://github.com/gravitee-io/issues/issues/11118)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Request response times spike when health checks are performed [#11141](https://github.com/gravitee-io/issues/issues/11141)

**Other**

* \[gravitee-policy-callout-http] Allow to evaluate variables as Object [#11137](https://github.com/gravitee-io/issues/issues/11137)

</details>


 
## Gravitee API Management 4.8.19 - January 30, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Double / when in the called url when using Service discovery plugin [#11076](https://github.com/gravitee-io/issues/issues/11076)

**Management API**

* Prevent multiple primary owners through ownership transfer [#11102](https://github.com/gravitee-io/issues/issues/11102)

**Portal**

* \[PORTAL] Filtering Problem  [#11028](https://github.com/gravitee-io/issues/issues/11028)

**Other**

* SSL enforcement policy issue [#11009](https://github.com/gravitee-io/issues/issues/11009)
* Group Management follow-up (still broken in some places) [#11042](https://github.com/gravitee-io/issues/issues/11042)
* \[Kafka Gateway] Side effects on upstream connection when EL is used to configure SASL [#11103](https://github.com/gravitee-io/issues/issues/11103)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* JAVA_OPTS displays password parameters in gateway logs [#11073](https://github.com/gravitee-io/issues/issues/11073)

**Management API**

* JAVA_OPTS displays password parameters in gateway logs [#11073](https://github.com/gravitee-io/issues/issues/11073)

</details>


 
## Gravitee API Management 4.8.18 - January 19, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Save changes button does not appear on policy studio when jwt policy is dropped [#11011](https://github.com/gravitee-io/issues/issues/11011)

</details>


 
## Gravitee API Management 4.8.17 - December 19, 2025
<details>

<summary>Bug Fixes</summary>

**Gateway**

* 504 Gateway Timeout logs show server as Null [#10295](https://github.com/gravitee-io/issues/issues/10295)
* V4 WebSocket backend fails when sec-websocket-protocol header is provided [#10987](https://github.com/gravitee-io/issues/issues/10987)

**Management API**

* Duplicate user entries appearing randomly in search results [#10744](https://github.com/gravitee-io/issues/issues/10744)
* Portal notification configuration upgrade failure after APIM upgrade [#11030](https://github.com/gravitee-io/issues/issues/11030)

**Console**

* Management UIs logout URL missing id_token_hint [#10399](https://github.com/gravitee-io/issues/issues/10399)
* Group Roles not shown until page refresh when added to a user [#11026](https://github.com/gravitee-io/issues/issues/11026)
* Headers in logs for V4 messages APIs not loading correctly in UI [#11027](https://github.com/gravitee-io/issues/issues/11027)

**Portal**

* Developer portal is impossible to use with a lot of applications [#10784](https://github.com/gravitee-io/issues/issues/10784)

**Other**

* Shared Policy Group data cache lost on API redeploy [#10797](https://github.com/gravitee-io/issues/issues/10797)

</details>


 
## Gravitee API Management 4.8.16 - December 10, 2025
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Incorrect HTTP request metrics for V4 APIs [#10994](https://github.com/gravitee-io/issues/issues/10994)
* Revert - disabled resource has no effect \[10831] [#11019](https://github.com/gravitee-io/issues/issues/11019)

**Management API**

* Silent failure when changing email to one already in use [#11017](https://github.com/gravitee-io/issues/issues/11017)

**Console**

* Silent failure when changing email to one already in use [#11017](https://github.com/gravitee-io/issues/issues/11017)

</details>



## Gravitee API Management 4.8.15 - December 5, 2025
<details>

<summary>Bug Fixes</summary>

**Gateway**

* v2 API with SSE Endpoint not receiving connection close event from client [#10766](https://github.com/gravitee-io/issues/issues/10766)
* Disabled OAuth2 resource has no effect - APIM OAuth2 plans continue allowing access [#10831](https://github.com/gravitee-io/issues/issues/10831)

**Management API**

* IDP role mapping computed each authentication cannot replace admin-set roles for IDP users [#10497](https://github.com/gravitee-io/issues/issues/10497)
* V4 APIs created via import always set the importing user as the primary owner [#10854](https://github.com/gravitee-io/issues/issues/10854)
* API out of sync using dynamic properties [#10917](https://github.com/gravitee-io/issues/issues/10917)
* Make API list search case insensitive [#10970](https://github.com/gravitee-io/issues/issues/10970)
* Redoc set as default is not working [#10988](https://github.com/gravitee-io/issues/issues/10988)
* Missing endpoint-request-uri in V4 API logs [#11004](https://github.com/gravitee-io/issues/issues/11004)

**Console**

* For a user, it should not be possible to change its group API role to something else than PO, if the group is a PO of at least one API. [#10685](https://github.com/gravitee-io/issues/issues/10685)
* V4 APIs created via import always set the importing user as the primary owner [#10854](https://github.com/gravitee-io/issues/issues/10854)

**Other**

* Cache-redis plugin 4.0.2 JDBC issue [#11013](https://github.com/gravitee-io/issues/issues/11013)

</details>

<details>

<summary>Improvements</summary>

**Console**

* V4 API log attribute order inconsistency [#10995](https://github.com/gravitee-io/issues/issues/10995)

**Other**

* Handle X-Forwarded-Prefix and X-Original-Forwarded-Host headers to properly build links for portal  [#10993](https://github.com/gravitee-io/issues/issues/10993)
* Client aborted during response missing in error transparency execution logs [#11006](https://github.com/gravitee-io/issues/issues/11006)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.8.14 - November 25, 2025

<details>

<summary>Bug Fixes</summary>

**Other**

* Lost api notifications after upgrade [#10924](https://github.com/gravitee-io/issues/issues/10924)
* Intermittent 503s on OAuth2 Introspection due to Stale Connection Reuse [#10984](https://github.com/gravitee-io/issues/issues/10984)

</details>

## Gravitee API Management 4.8.13 - November 21, 2025

<details>

<summary>Bug Fixes</summary>

**Management API**

* Shared policy not being executed in debug mode [#10885](https://github.com/gravitee-io/issues/issues/10885)
* Valid OpenAPI are being rejected at import for v4 APIs [#10975](https://github.com/gravitee-io/issues/issues/10975)

**Console**

* Applications Graph analytics issue [#10837](https://github.com/gravitee-io/issues/issues/10837)
* Export was exposing unwanted `hrid` field in CRD export [#10937](https://github.com/gravitee-io/issues/issues/10937)

**Portal**

* Documentation pages in new dev portal show misaligned content [#10947](https://github.com/gravitee-io/issues/issues/10947)
* New Developer Portal - Guide Navigation Redirects Incorrectly [#10962](https://github.com/gravitee-io/issues/issues/10962)

**Other**

* Cannot use access\_token in SASL JAAS config for OAUTHBEARER mechanism [#10927](https://github.com/gravitee-io/issues/issues/10927)
* AI Prompt Token Tracking Policy skipped with Non-Strict application/json Content-Type [#10964](https://github.com/gravitee-io/issues/issues/10964)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Redis - Unable to connect to Redis WRONGPASS invalid username-password pair or user is disabled [#10966](https://github.com/gravitee-io/issues/issues/10966)

**Management API**

* User groups API now supports filtering by environmentId query parameter [#10788](https://github.com/gravitee-io/issues/issues/10788)

**Other**

* Allow Json validation policy to use a nullable field if provided in schema [#10828](https://github.com/gravitee-io/issues/issues/10828)
* OpenTelemetry API gateway attribute values and trace linking [#10898](https://github.com/gravitee-io/issues/issues/10898)
* Performance Optimization for API Configuration Validation [#10989](https://github.com/gravitee-io/issues/issues/10989)

</details>

## Gravitee API Management 4.8.12 - November 7, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Allow disabling Vertx Native Transport [#10889](https://github.com/gravitee-io/issues/issues/10889)
* Sec-WebSocket-Protocol header not propagated in WebSocket connections for v4 APIs [#10950](https://github.com/gravitee-io/issues/issues/10950)

**Management API**

* Using payload filter in v2 API logs does not always return correct number of results [#10747](https://github.com/gravitee-io/issues/issues/10747)
* Difference between policy names based on the creation method. [#10803](https://github.com/gravitee-io/issues/issues/10803)
* Search API feature not working on Developer Portal [#10892](https://github.com/gravitee-io/issues/issues/10892)
* Path mapping on import fails for certain paths [#10909](https://github.com/gravitee-io/issues/issues/10909)

**Console**

* Applied filter tags disappear in log view [#10931](https://github.com/gravitee-io/issues/issues/10931)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* API traffic runtime logs incorrectly show endpoint response 200 [#10896](https://github.com/gravitee-io/issues/issues/10896)

**Console**

* Update Management API connection failure banner copy [#10945](https://github.com/gravitee-io/issues/issues/10945)

**Other**

* Enable configurable API Key header name in API Key plan [#10939](https://github.com/gravitee-io/issues/issues/10939)

</details>

## Gravitee API Management 4.8.11 - October 24, 2025

<details>

<summary>Bug Fixes</summary>

**Management API**

* Flow id missing in create api response of V4 APIs [#10888](https://github.com/gravitee-io/issues/issues/10888)
* Visibility flag is not getting updated as part of api creation using mAPI [#10895](https://github.com/gravitee-io/issues/issues/10895)
* Federation Agent connection causes ThreadBlocked while fetching token [#10913](https://github.com/gravitee-io/issues/issues/10913)

**Console**

* Fetching groups for an application takes a really long time [#10709](https://github.com/gravitee-io/issues/issues/10709)
* Impossible to delete member group [#10836](https://github.com/gravitee-io/issues/issues/10836)

**Other**

* Webhook Entrypoint: Linear retry delay incorrectly interpreted as milliseconds instead of seconds [#10520](https://github.com/gravitee-io/issues/issues/10520)
* Ensure IPv4 backward compatibility in docker images [#10859](https://github.com/gravitee-io/issues/issues/10859)
* Requests blocked (403) when IP Filtering Policy contains both hostname and IP [#10866](https://github.com/gravitee-io/issues/issues/10866)
* Inconsistency in portal sub-path configuration between IPv4 and IPv6 NGINX files [#10904](https://github.com/gravitee-io/issues/issues/10904)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* 502 Bad Gateway Error when backend response headers exceed endpoint size limit [#10863](https://github.com/gravitee-io/issues/issues/10863)

**Console**

* 502 Bad Gateway Error when backend response headers exceed endpoint size limit [#10863](https://github.com/gravitee-io/issues/issues/10863)

</details>

## Gravitee API Management 4.8.10 - October 17, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Debug mode can trigger ThreadBlocked with Bridge repository [#10886](https://github.com/gravitee-io/issues/issues/10886)

**Console**

* Adding a policy at Org level causes a "HTTP 404 Not Found" error in UI. [#10666](https://github.com/gravitee-io/issues/issues/10666)

</details>

<details>

<summary>Improvements</summary>

**Console**

* New updated API picture & background not visible without refreshing the page [#10857](https://github.com/gravitee-io/issues/issues/10857)

**Helm Charts**

* Gravitee Gateway removes password attribute from SSL section when password is empty string "" [#10861](https://github.com/gravitee-io/issues/issues/10861)

</details>

## Gravitee API Management 4.8.9 - October 10, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Read timeout on v4 returns 500 [#10767](https://github.com/gravitee-io/issues/issues/10767)
* EL request.xmlContent Fails with XML Declaration [#10842](https://github.com/gravitee-io/issues/issues/10842)
* Impossible to increase backend HTTP/2 window sizes [#10852](https://github.com/gravitee-io/issues/issues/10852)

**Management API**

* Image not updated with mAPI [#10809](https://github.com/gravitee-io/issues/issues/10809)
* Error when trying to retrieve the portal notification settings [#10870](https://github.com/gravitee-io/issues/issues/10870)

**Other**

* Two users created with identical email addresses [#10423](https://github.com/gravitee-io/issues/issues/10423)
* Webhook Entrypoint: "No Retry" configuration ignores setting and uses default linear retry. [#10519](https://github.com/gravitee-io/issues/issues/10519)
* Upgrader error on PortalNotificationConfig repository when upgrading from 4.2 to 4.8 [#10847](https://github.com/gravitee-io/issues/issues/10847)
* Custom API keys are truncated to 64 characters when created through the console UI [#10873](https://github.com/gravitee-io/issues/issues/10873)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Character length for API description is only 4000 for Postgres [#10825](https://github.com/gravitee-io/issues/issues/10825)
* File reporter creates empty log files despite event exclusion. [#10853](https://github.com/gravitee-io/issues/issues/10853)

</details>

## Gravitee API Management 4.8.8 - September 26, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway rejects client certificates missing BEGIN/END markers in X-Gravitee-Client-Cert header [#10816](https://github.com/gravitee-io/issues/issues/10816)

**Management API**

* Unable to search federated APIs using metadata [#10676](https://github.com/gravitee-io/issues/issues/10676)
* Group edit fails for APIs with missing visibility [#10804](https://github.com/gravitee-io/issues/issues/10804)
* Health-check endpoint target returns type instead of full URL after 4.8 upgrade [#10818](https://github.com/gravitee-io/issues/issues/10818)

**Console**

* Prevent multiple primary owners when API Primary Owner mode is set to Group [#10629](https://github.com/gravitee-io/issues/issues/10629)
* Gap between the "Health Check Dashboard" date and the "Dashboard API Traffic" date [#10813](https://github.com/gravitee-io/issues/issues/10813)
* Audit history shows incorrect API groups and path mappings deletion [#10814](https://github.com/gravitee-io/issues/issues/10814)
* Image appears too large inside dropdown menu [#10819](https://github.com/gravitee-io/issues/issues/10819)

**Helm Charts**

* Frequent Prometheus endpoint calls can cause OOM errors [#10466](https://github.com/gravitee-io/issues/issues/10466)

**Other**

* IPV6 CIDR ranges do not work in the IP filtering policy [#10656](https://github.com/gravitee-io/issues/issues/10656)
* Using Check Topic Existence with the AWS MSK IAM SASL mechanism results in errors [#10746](https://github.com/gravitee-io/issues/issues/10746)
* Remove corrupted subscriptions from database [#10821](https://github.com/gravitee-io/issues/issues/10821)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Character length for entrypoints is only 64 for Postgres [#10698](https://github.com/gravitee-io/issues/issues/10698)

**Helm Charts**

* Add helm.sh/chart to pod template annotations [#10832](https://github.com/gravitee-io/issues/issues/10832)

**Other**

* \[JSON threat protection policy] add an option to block JSON with duplicated keys [#10841](https://github.com/gravitee-io/issues/issues/10841)
* OAS Plugin decoding issue – validation fails with encoded values [#10845](https://github.com/gravitee-io/issues/issues/10845)

</details>

## Gravitee API Management 4.8.7 - September 12, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Unable to retrieve secrets from HashiCorp[#10760](https://github.com/gravitee-io/issues/issues/10760)

**Management API**

* Memory issues when loading audit events [#10582](https://github.com/gravitee-io/issues/issues/10582)
* Heavy latencies using Audit section with a larger number of apps.[#10783](https://github.com/gravitee-io/issues/issues/10783)
* Audit History groups fetch timeout[#10682](https://github.com/gravitee-io/issues/issues/10682)
* Bad behavior on weighted round robin[#10405](https://github.com/gravitee-io/issues/issues/10405)
* Dynamic Properties configuration is not exported when exporting a V4 API[#10726](https://github.com/gravitee-io/issues/issues/10726)

**Console**

* Unable to import path mapping from swagger document [#10810](https://github.com/gravitee-io/issues/issues/10810)
* Alert creation form missing fields on smaller screens[#10823](https://github.com/gravitee-io/issues/issues/10823)
* Slow loading when viewing 'Tasks' on Console[#10650](https://github.com/gravitee-io/issues/issues/10650)
* Bad behavior on weighted round robin[#10405](https://github.com/gravitee-io/issues/issues/10405)

**Other**

* Elastic reporter fails with ES7 and V4 Proxy API[#10772](https://github.com/gravitee-io/issues/issues/10772)
* APIs with MCP enabled require the Accept header to be present in debug requests [#10652](https://github.com/gravitee-io/issues/issues/10652)

</details>

## Gravitee API Management 4.8.6 - September 1, 2025

<details>

<summary>Security</summary>

* Harden authorization controls for the automation API [#10771](https://github.com/gravitee-io/issues/issues/10771)

</details>

## Gravitee API Management 4.8.5 - August 29, 2025

<details>

<summary>Bug Fixes</summary>

**Management API**

* Random configuration fields updated when associating a group to an API [#10632](https://github.com/gravitee-io/issues/issues/10632)
* Unable to Sync API [#10662](https://github.com/gravitee-io/issues/issues/10662)
* Import V4 definition won't set flowExecution's matchRequired attribute [#10715](https://github.com/gravitee-io/issues/issues/10715)
* User with an ADMIN environment role is unable to view a documentation page they just created in the Admin Console, receiving a 401 Unauthorized error [#10749](https://github.com/gravitee-io/issues/issues/10749)
* API V4 export does not include CORS configuration [#10755](https://github.com/gravitee-io/issues/issues/10755)

**Console**

* Random configuration fields updated when associating a group to an API [#10632](https://github.com/gravitee-io/issues/issues/10632)
* Orphan gateways result in other gateways not being displayed in the console UI [#10653](https://github.com/gravitee-io/issues/issues/10653)
* User with an ADMIN environment role is unable to view a documentation page they just created in the Admin Console, receiving a 401 Unauthorized error [#10749](https://github.com/gravitee-io/issues/issues/10749)
* Current page of paged application api resource is off by 1 [#10756](https://github.com/gravitee-io/issues/issues/10756)
* Application name has max length limit only when updating in the UI [#10761](https://github.com/gravitee-io/issues/issues/10761)
* Primary group owner field is inaccessible when creating v2 APIs [#10762](https://github.com/gravitee-io/issues/issues/10762)

**Other**

* Kafka ACLs not properly refreshed during fetch [#10735](https://github.com/gravitee-io/issues/issues/10735)
* Kafka ACL - optimize ActionFilter instantiation [#10745](https://github.com/gravitee-io/issues/issues/10745)
* Kafka Gateway - ACL Policy Issue for Virtual Topics [#10754](https://github.com/gravitee-io/issues/issues/10754)

</details>

## Gravitee API Management 4.8.4 - August 14, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Bump gravitee-endpoint-rabbitmq post APIM-10477 [#10741](https://github.com/gravitee-io/issues/issues/10741)

**Management API**

* Searching with ownerName in Developer Portal does not result in correct behaviour after a change in the group name. [#10380](https://github.com/gravitee-io/issues/issues/10380)
* The first deployments of a v2 API have a repeat publish number in the audit history [#10566](https://github.com/gravitee-io/issues/issues/10566)
* Updates to individual API endpoint configurations do not prompt the deploy API banner [#10568](https://github.com/gravitee-io/issues/issues/10568)
* V4 plan update without validation field can cause API error [#10660](https://github.com/gravitee-io/issues/issues/10660)
* Application creation error [#10717](https://github.com/gravitee-io/issues/issues/10717)
* Api not being able to be deploy when out of sync [#10725](https://github.com/gravitee-io/issues/issues/10725)
* Stale Search Index After API Ownership Transfer [#10730](https://github.com/gravitee-io/issues/issues/10730)

**Console**

* “Delete” button disappears for folders and pages when the browser window is too narrow [#10692](https://github.com/gravitee-io/issues/issues/10692)
* APIM Console - Long email in User Account causing display issue [#10734](https://github.com/gravitee-io/issues/issues/10734)

**Portal**

* Use of additional config metadata in portal API when creating applications [#10563](https://github.com/gravitee-io/issues/issues/10563)

**Other**

* Http code 0 in log list while log details gives a code 200 prevent correct count in analytics [#10607](https://github.com/gravitee-io/issues/issues/10607)
* \[gravitee-policy-kafka-acl] Partial authorization on a multi topics PRODUCE & FETCH [#10714](https://github.com/gravitee-io/issues/issues/10714)
* \[MCP Entrypoint] POST operation through the MCP server gives a 500 / timeout. [#10720](https://github.com/gravitee-io/issues/issues/10720)
* UI Bug: Management Console application logs headers are truncated/squished with long values [#10721](https://github.com/gravitee-io/issues/issues/10721)
* OOM error in gateway when management repository becomes unresponsive causes worker thread starvation and analytics reporter blockage [#10723](https://github.com/gravitee-io/issues/issues/10723)
* A2A Proxy does not support Strands AI SDK [#10743](https://github.com/gravitee-io/issues/issues/10743)
* Gravitee gateway sending thousands of requests per second [#10732](https://github.com/gravitee-io/issues/issues/10732)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Add generic consumer to PROTOBUF-JSON plugin [#10716](https://github.com/gravitee-io/issues/issues/10716)
* Update oas-validation policy's swagger-request-validator version [#10742](https://github.com/gravitee-io/issues/issues/10742)

</details>

## Gravitee API Management 4.8.3 - August 1, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Heap memory possible leakage due to missing equals and hashcode methods on all fields. [#10701](https://github.com/gravitee-io/issues/issues/10701)

**Management API**

* Groups Mappings do not work if no Default Role is selected to API and Application [#10271](https://github.com/gravitee-io/issues/issues/10271)
* Sharding Tag Persists on API preview After Deletion [#10626](https://github.com/gravitee-io/issues/issues/10626)
* Unable to search by label for v4 APIs [#10671](https://github.com/gravitee-io/issues/issues/10671)
* If we send null for the groups field the value should not be updated in DB in any scenario (PO is a user, PO is a group, etc) [#10686](https://github.com/gravitee-io/issues/issues/10686)

**Console**

* The error key CLIENT\_ABORTED\_DURING\_RESPONSE\_ERROR is not present in the console UI. [#10683](https://github.com/gravitee-io/issues/issues/10683)

**Portal**

* Portal Try it Out feature taking a long time to load [#10595](https://github.com/gravitee-io/issues/issues/10595)
* Openapi contracts with binary examples can not be read by the dev portal [#10639](https://github.com/gravitee-io/issues/issues/10639)

**Other**

* JDBC Error in Gravitee when querying large number of applications using IN clause [#10496](https://github.com/gravitee-io/issues/issues/10496)
* Console : Image Not Fitting Avatar Due to Aspect Ratio [#10649](https://github.com/gravitee-io/issues/issues/10649)
* Unable to modify set/replace/append headers in the UI for the Transform Headers policy [#10655](https://github.com/gravitee-io/issues/issues/10655)
* Unable to access Logs details [#10695](https://github.com/gravitee-io/issues/issues/10695)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Disable cleanup events and audits services by default [#10708](https://github.com/gravitee-io/issues/issues/10708)

</details>

## Gravitee API Management 4.8.2 - July 18, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Traceparent HTTP header is not available in the policy chain [#10511](https://github.com/gravitee-io/issues/issues/10511)
* Kafka TLS keystore loaded too many times [#10646](https://github.com/gravitee-io/issues/issues/10646)

**Management API**

* Wrong count in the analytics of API v4 [#10604](https://github.com/gravitee-io/issues/issues/10604)
* Entrypoint cannot be found error when using tags [#10667](https://github.com/gravitee-io/issues/issues/10667)

**Console**

* Identity provider roles mapping UI bug [#10503](https://github.com/gravitee-io/issues/issues/10503)
* Instances of calling the groups endpoint on create V2 API page time out when a large number of groups exist [#10603](https://github.com/gravitee-io/issues/issues/10603)

**Other**

* Mock policy is not generated if the openAPI spec data uses a type of string and format of date-time [#10619](https://github.com/gravitee-io/issues/issues/10619)
* \[Kafka Offloading Policy] Large Payloads Support [#10674](https://github.com/gravitee-io/issues/issues/10674)

</details>

## Gravitee API Management 4.8.1 - July 7, 2025

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Hardcoded value for health check in 4.7 versions and above in docker images ( for both gateway and mapi ) [#10644](https://github.com/gravitee-io/issues/issues/10644)

**Management API**

* Subscriptions in the subscriptions tab of an application seem to only show the first 10 item [#10529](https://github.com/gravitee-io/issues/issues/10529)
* Users with both group inheritance and individual access to applications are limited in which applications to which they can subscribe [#10601](https://github.com/gravitee-io/issues/issues/10601)
* Hardcoded value for health check in 4.7 versions and above in docker images ( for both gateway and mapi ) [#10644](https://github.com/gravitee-io/issues/issues/10644)
* Debug mode for v4 proxy apis returns a 500 response [#10648](https://github.com/gravitee-io/issues/issues/10648)
* Using jsonPath in Assign Attributes policy prevents sending transformed body in HTTP Callout policy

**Console**

* Wrong display when adding a user to a group [#10558](https://github.com/gravitee-io/issues/issues/10558)
* Prevent API Modification for Unauthorized API Users [#10594](https://github.com/gravitee-io/issues/issues/10594)

**Portal**

* Subscriptions in the subscriptions tab of an application seem to only show the first 10 item [#10529](https://github.com/gravitee-io/issues/issues/10529)

**Other**

* Unable to add a group to an existing user using console [#10378](https://github.com/gravitee-io/issues/issues/10378)
* Console : Categories Page doesn't show updated image for any category [#10523](https://github.com/gravitee-io/issues/issues/10523)
* Primary owner Group should not be removed from an API [#10580](https://github.com/gravitee-io/issues/issues/10580)
* Custom policy depending on gravitee-resource-oauth2-provider-generic [#10620](https://github.com/gravitee-io/issues/issues/10620)
* Portal Theme Settings : UNABLE to change Theme color [#10647](https://github.com/gravitee-io/issues/issues/10647)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Enable multi-tenant support for Dictionaries by default [#10637](https://github.com/gravitee-io/issues/issues/10637)

**Other**

* Increase character limit of condition field in flow\_selectors table [#10560](https://github.com/gravitee-io/issues/issues/10560)

</details>
