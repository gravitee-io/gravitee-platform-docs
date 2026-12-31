---
hidden: false
noIndex: false
description: The API Management 4.13 changelog lists the bug fixes in each patch release, with a link to the GitHub issue for every fix. Find the fixes in your release.
---

# APIM 4.13.x
 
## Gravitee API Management 4.13.29 - December 31, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* Gamma Agent Management "Models" view out of sync [#12201](https://github.com/gravitee-io/issues/issues/12201)
* LLM Proxy: round robin stops alternating when "Force next endpoint on failure" is enabled

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.28 - December 23, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

* Webhook entrypoint ignores http.readTimeout [#12142](https://github.com/gravitee-io/issues/issues/12142)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.26 - December 21, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* \[Gamma] Agent Management - Entrypoint shows the default value instead of the tag entrypoint [#12194](https://github.com/gravitee-io/issues/issues/12194)

**Other**

* LLM Proxy OpenAI / OPEN_AI_COMPATIBLE: only choices\[0] is returned when n > 1 [#12129](https://github.com/gravitee-io/issues/issues/12129)
* Rolling upgrade from 4.12.x to 4.13.x never completes when rate limiting uses Hazelcast [#12145](https://github.com/gravitee-io/issues/issues/12145)
* V2 to V4 migration leaves the API partially migrated when the dynamic properties JOLT transformation is invalid [#12195](https://github.com/gravitee-io/issues/issues/12195)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.25 - December 18, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* SSL options schema rejects a "None" trust store or key store saved with an empty type [#12199](https://github.com/gravitee-io/issues/issues/12199)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.24 - December 18, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* New Developer Portal: default homepage "Get started" button leads to a 404 (/guides) [#11894](https://github.com/gravitee-io/issues/issues/11894)
* Category text overhand [#12103](https://github.com/gravitee-io/issues/issues/12103)

**Other**

* Classic Console shows 0 subscribed events for API notifications inherited from a group [#12170](https://github.com/gravitee-io/issues/issues/12170)
* \[Helm] Gamma console base href not applied [#12178](https://github.com/gravitee-io/issues/issues/12178)
* \[Gamma] Console fails to start under a sub-path: constants.json requested from host root [#12180](https://github.com/gravitee-io/issues/issues/12180)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.22 - December 15, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Nginx portal config difference with IPV4_ONLY (no /next) [#12080](https://github.com/gravitee-io/issues/issues/12080)

**Event Stream Management**

* Webhook entrypoint forwards the Kafka record Host header and overrides the callback URL host [#12144](https://github.com/gravitee-io/issues/issues/12144)

**AI Agent Management**

* \[APIM]\[llm-proxy 5.0.0-alpha.14] BEDROCK provider forwards the client file name verbatim as Converse `DocumentBlock.name`: any name with a dot ("report.pdf") is rejected by Bedrock with a 400 [#11965](https://github.com/gravitee-io/issues/issues/11965)
* LLM Proxy VERTEX_AI: valid responseJsonSchema with a type list is converted into an invalid responseSchema (400 from Vertex) [#12070](https://github.com/gravitee-io/issues/issues/12070)
* AIM MCP proxy upsert and dry run fail with HTTP 500 (NoSuchMethodError on VerifyApiPathsUseCase.Request) [#12184](https://github.com/gravitee-io/issues/issues/12184)

**Other**

* LLM Proxy connector logs NOT_IMPLEMENTED endpoint mismatches (e.g. count_tokens on Bedrock) as ERROR "Unable to connect to LLM" with full stack trace [#11808](https://github.com/gravitee-io/issues/issues/11808)
* GitLab fetcher can’t fetch files whose path contains a space [#12004](https://github.com/gravitee-io/issues/issues/12004)
* \[Gateway] Subscriptions of a deleted plan stay in the gateway memory and shared API keys get mapped to them, causing 401 “The subscription has expired” [#12093](https://github.com/gravitee-io/issues/issues/12093)
* Gateway leaks Netty direct memory when a backend connection is closed while its response is paused (Vert.x 5.0.12, VertxConnection pending queue) [#12156](https://github.com/gravitee-io/issues/issues/12156)
* JDBC - application Domain, picture and background are emptied when upgrading from 4.8.11 to 4.13.x [#12171](https://github.com/gravitee-io/issues/issues/12171)
* Rejecting a promotion fails while parsing the API definition version [#12172](https://github.com/gravitee-io/issues/issues/12172)
* Gateway loses an environment HTTP domain when the CP re-saves the same host; context-path APIs 404 until restart [#12173](https://github.com/gravitee-io/issues/issues/12173)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.21 - December 14, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* JS file missing from portal UI container image [#12055](https://github.com/gravitee-io/issues/issues/12055)
* The New Developer Portal drops the logo and favicon, and the Console theme editor stays blank, when a portal theme sets only the primary color. [#12079](https://github.com/gravitee-io/issues/issues/12079)
* Developer Portal: Swagger UI "Authorize" fails with TypeError: r is not a function when "Use PKCE with OAuth" is enabled [#12089](https://github.com/gravitee-io/issues/issues/12089)

**AI Agent Management**

* \[APIM]\[llm-proxy 5.1.0] VERTEX_AI: reasoning_effort mapped to thinkingBudget for gemini-4-hydrogen / carbon / neon [#12116](https://github.com/gravitee-io/issues/issues/12116)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.20 - December 11, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* LLM Proxy: Anthropic prompt-cache usage lost - cache tokens missing from cost analytics (ANTHROPIC) or billed as input (BEDROCK) [#11989](https://github.com/gravitee-io/issues/issues/11989)
* LLM proxy reasoning summary not being returned [#12141](https://github.com/gravitee-io/issues/issues/12141)
* LLM Proxy: OpenAI-format usage from an Anthropic upstream leaves prompt-cache tokens out of input_tokens / prompt_tokens [#12158](https://github.com/gravitee-io/issues/issues/12158)

**Other**

* API score rulesets UI horizontal scroll bug [#11795](https://github.com/gravitee-io/issues/issues/11795)
* Environment-level documentation import with auto-fetch creates a new copy of all imported pages on every auto-fetch run, leading to Management API OutOfMemoryError [#12117](https://github.com/gravitee-io/issues/issues/12117)
* Legacy v2 engine logs "Stream reset: 0" and "IllegalStateException: Response head already sent" at ERROR [#12134](https://github.com/gravitee-io/issues/issues/12134)
* DCR OAuth2 requests not using the configured HTTP proxy in Gravitee APIM Management API [#12157](https://github.com/gravitee-io/issues/issues/12157)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.19 - December 10, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* SQL Server Hard Limit on Total APIs in an Environment [#12057](https://github.com/gravitee-io/issues/issues/12057)
* APIM Console / Management API fails with large API definition: Cannot read properties of null (reading 'pagination') [#12123](https://github.com/gravitee-io/issues/issues/12123)
* Skill upload with an existing name returns HTTP 500 with the raw MongoDB error and leaves an orphaned package [#12131](https://github.com/gravitee-io/issues/issues/12131)
* v2 API Logs: HTTP Status filter has no 499, and shows empty when opened from Overview with a 499 filter [#12139](https://github.com/gravitee-io/issues/issues/12139)
* Tracing: a policy without a condition reports another instance's condition and "executed" flag

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.18 - December 9, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* \[JDBC] Alerts list causes OutOfMemoryError on the Management API when an alert has a large event history [#11943](https://github.com/gravitee-io/issues/issues/11943)
* OAS Validation (OAS 3.1) rejects valid multipart/form-data and binary request bodies [#12073](https://github.com/gravitee-io/issues/issues/12073)
* Logs Plan filter returns only the first 10 plans, so closed plans hide published and deprecated ones. [#12127](https://github.com/gravitee-io/issues/issues/12127)
* SSE entrypoint blocks the event loop with large multi-line messages since 4.11.32 [#12149](https://github.com/gravitee-io/issues/issues/12149)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.17 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Automation API: an API update wipes plan hrids, and a failed update leaves them null [#12135](https://github.com/gravitee-io/issues/issues/12135)

**AI Agent Management**

* LLM proxy detail returns "not found" for API members who are not the primary owner [#12121](https://github.com/gravitee-io/issues/issues/12121)
* Gamma JWT plans have no Client ID claim field for Agent Management Proxies [#12122](https://github.com/gravitee-io/issues/issues/12122)

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)
* cache-redis Sentinel mode authenticates to Sentinel as default with the data password [#12110](https://github.com/gravitee-io/issues/issues/12110)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.16 - December 7, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.15 - December 7, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* MCP entrypoint: tools/call with an unknown tool or invalid arguments answers a bare HTTP 500 instead of a JSON-RPC response [#12091](https://github.com/gravitee-io/issues/issues/12091)

**AI Agent Management**

* LLM Proxy: requests with a non-JSON body on unlisted OpenAI paths are rejected with 400 mapping_error instead of being forwarded (e.g. multipart POST /files) [#12105](https://github.com/gravitee-io/issues/issues/12105)

**Other**

* Invalid Vault path returns 504 instead of error after deploy/restart [#12000](https://github.com/gravitee-io/issues/issues/12000)
* V4 HTTP proxy APIs return a truncated response body (HTTP 200) when endpoint Keep-Alive is disabled [#12030](https://github.com/gravitee-io/issues/issues/12030)
* Create API tool: an API documented only through Gamma API Proxy → Documentation is not offered as a tool source [#12066](https://github.com/gravitee-io/issues/issues/12066)
* Deleting an application fails with HTTP 500 when one of its subscriptions has no API reference [#12074](https://github.com/gravitee-io/issues/issues/12074)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.14 - December 4, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Next Gen portal does not show an error when closing a subscription is forbidden [#11940](https://github.com/gravitee-io/issues/issues/11940)
* Deleting an API leaves its portal navigation entry published, shown as an empty node [#11963](https://github.com/gravitee-io/issues/issues/11963)

**Other**

* Gamma dashboard line charts disappear when reduced motion is on [#12040](https://github.com/gravitee-io/issues/issues/12040)
* Async rate limit stays disabled until gateway restart when a request is dropped while waiting for the per-key lock [#12120](https://github.com/gravitee-io/issues/issues/12120)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.13 - December 3, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Manual Refresh Needed to View "Authentication is required to view this folder" Folders After Login [#11933](https://github.com/gravitee-io/issues/issues/11933)
* Portal navigation editor accepts a whitespace-only title and loses the input on the server error [#11962](https://github.com/gravitee-io/issues/issues/11962)
* When new Developer Portal set as default, Console “Open Website” link opens a 404 page [#12039](https://github.com/gravitee-io/issues/issues/12039)
* JS file missing from portal UI container image [#12055](https://github.com/gravitee-io/issues/issues/12055)

**AI Agent Management**

* LLM Proxy: SSE streaming delivered in a single burst (APIM 4.12.25) [#12028](https://github.com/gravitee-io/issues/issues/12028)

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* notifiers.webhook.whitelist does not restrict API Notification webhooks [#11993](https://github.com/gravitee-io/issues/issues/11993)
* Automation API rejects flowExecution.mode: best-match produced by CRD export [#12008](https://github.com/gravitee-io/issues/issues/12008)
* Organization flows with sharding tags are ignored [#12015](https://github.com/gravitee-io/issues/issues/12015)
* Redis cache resource loses its host and connects to localhost after saving [#12042](https://github.com/gravitee-io/issues/issues/12042)
* \[Portal] API Product subscription breaks navigation (500 NPE) when user cannot see a PRIVATE API [#12044](https://github.com/gravitee-io/issues/issues/12044)
* Subscriber is not emailed when their subscription is accepted or rejected (additional recipients are dropped in NotifierServiceImpl) [#12051](https://github.com/gravitee-io/issues/issues/12051)
* OAS Validation returns only a generic error for an OpenAPI 3.1 specification [#12053](https://github.com/gravitee-io/issues/issues/12053)
* Create API tool: an API documented only through Gamma API Proxy → Documentation is not offered as a tool source [#12066](https://github.com/gravitee-io/issues/issues/12066)
* /responses: response ID with prefix on POST, without prefix on GET [#12126](https://github.com/gravitee-io/issues/issues/12126)
* API Key plan: apiKeyHeader schema pattern rejects header names containing an underscore [#12132](https://github.com/gravitee-io/issues/issues/12132)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Requests rejected for an expired JWT are logged as “Unknown application (keyless)” although the subscription was resolved [#11968](https://github.com/gravitee-io/issues/issues/11968)
* apim3 Helm chart: dnsConfig and dnsPolicy cannot be set on component pods [#11994](https://github.com/gravitee-io/issues/issues/11994)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.13.12 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

*  Pods crash when JWKS is unavailable [#12076](https://github.com/gravitee-io/issues/issues/12076)

**Other**

* Alert template "Automatically create this alert for every new API" is not applied to v4 APIs [#12031](https://github.com/gravitee-io/issues/issues/12031)
* Redis cache resource rejects "ssl": true from older API definitions [#12043](https://github.com/gravitee-io/issues/issues/12043)
* API alert with RATE condition missing comparison is persisted despite a 500 and breaks the API alerts list [#12056](https://github.com/gravitee-io/issues/issues/12056)
* Management API v1 OpenAPI spec: wrong 201 schema for POST /applications/{application}/certificates, and Date fields typed as date-time but sent as epoch millis [#12107](https://github.com/gravitee-io/issues/issues/12107)
* Console SSO login fails when console.authentication.expose.idToken is set to false [#12115](https://github.com/gravitee-io/issues/issues/12115)
* Policy Studio code editor text matches the background when reduced motion is on [#12119](https://github.com/gravitee-io/issues/issues/12119)

</details>

## Gravitee API Management 4.13.11 - November 29, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Federated API ingest does not set environmentId on plans: plan insert fails on JDBC, and plans are saved without an environment on MongoDB [#12090](https://github.com/gravitee-io/issues/issues/12090)

</details>

<details>

<summary>Security</summary>

* Security improvements

</details>

## Gravitee API Management 4.13.10 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements

</details>

## Gravitee API Management 4.13.9 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Gamma plan form never lists documentation pages as options for general conditions [#12045](https://github.com/gravitee-io/issues/issues/12045)
* Gateway: V2 endpoint health checks keep running with stale configuration after a deployed API is migrated to V4 (survive API stop/delete, until gateway restart) [#12096](https://github.com/gravitee-io/issues/issues/12096)

</details>


 
## Gravitee API Management 4.13.8 - November 26, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Switching pages keeps the previous page’s scroll position instead of opening at the top in New Developer Portal [#12022](https://github.com/gravitee-io/issues/issues/12022)

**AI Agent Management**

* MCP Studio: tools/call on API tools never returns structuredContent although tools/list advertises an outputSchema [#12035](https://github.com/gravitee-io/issues/issues/12035)

**Other**

* Emulate v4 engine: rate-limit counters shared across flows when policies use the same key [#11991](https://github.com/gravitee-io/issues/issues/11991)
* V4 WebSocket proxy: backend frames larger than 64 KiB break the connection (client gets close code 400); backend-side frame limit ignores maxWebSocketFrameSize and is not configurable [#12032](https://github.com/gravitee-io/issues/issues/12032)

</details>


 
## Gravitee API Management 4.13.7 - November 24, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Console charts of the AngularJS screens (API analytics, dashboards) render with a black background since 4.13.6 [#12109](https://github.com/gravitee-io/issues/issues/12109)

**Other**

* Shared API key rejected (401) on all gateways after an API redeploy when the key is linked to a CLOSED subscription on the same plan [#11958](https://github.com/gravitee-io/issues/issues/11958)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* Shared API key returns 401 after redeploy when a revoked key has the same value [#12081](https://github.com/gravitee-io/issues/issues/12081)

</details>


 
## Gravitee API Management 4.13.6 - November 20, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)

</details>


 
## Gravitee API Management 4.13.5 - November 19, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic Portal hides the client registration provider's error when it refuses an application's registration [#12072](https://github.com/gravitee-io/issues/issues/12072)

**Other**

* Kafka Gateway closes the connection when a broker response arrives after kafka.requestTimeout [#12077](https://github.com/gravitee-io/issues/issues/12077)
* Elasticsearch reporter silently loses documents that Elasticsearch rejects or cannot receive: no retry, no log, no dropped count [#12078](https://github.com/gravitee-io/issues/issues/12078)
* GitHub fetcher imports files larger than 1 MB as empty content [#12083](https://github.com/gravitee-io/issues/issues/12083)
* API “Sharding tags” page lists tags the user is not allowed to use (Classic console and Gamma) [#12085](https://github.com/gravitee-io/issues/issues/12085)
* the "Cache name" list of the Cache policy does not show the API's cache resources

</details>


 
## Gravitee API Management 4.13.4 - November 13, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic portal pages show "Page not found" on refresh or direct link when New Developer Portal is the default [#11854](https://github.com/gravitee-io/issues/issues/11854)
* Portal does not show an error when an application update uses a client ID that already exists [#11935](https://github.com/gravitee-io/issues/issues/11935)
* New Developer Portal: internal documentation links (absolute paths) return a 404 [#12003](https://github.com/gravitee-io/issues/issues/12003)
* AI Semantic Caching policy wipes the additional metrics reported by other policies [#12061](https://github.com/gravitee-io/issues/issues/12061)

**Other**

* V4 health check: POST body not sent to the backend [#12023](https://github.com/gravitee-io/issues/issues/12023)
* OAS Validation (OAS 3.1) rejects query parameters declared via $ref as “Unexpected query parameters” [#12038](https://github.com/gravitee-io/issues/issues/12038)
* V4 HTTP health check: default values (assertion, thresholds, overrideEndpointPath) no longer applied when omitted, so endpoints are always marked down (4.13 regression) [#12048](https://github.com/gravitee-io/issues/issues/12048)
* Upgrade failure on graviteeio-apim-rest-api-4x (4.13.1 to 4.13.3) due to false version detection in preinstall script [#12054](https://github.com/gravitee-io/issues/issues/12054)
* Policy Studio: new Avro to Protobuf step with inline schemas can't be saved
* Policy Studio cannot save an Avro to Protobuf step that uses a Schema Registry
* Policy Studio blocks Save on Avro JSON Transformation steps with a mapping turned off
* Gateway Redis cache never overwrites an entry, `containsKey` always returns false, and the cache's time to live is ignored

</details>

<details>

<summary>Deprecations</summary>

**Docker images**

* Alpine Linux images of the Gateway and the Management API are deprecated. From 4.13.4, the `graviteeio/apim-gateway` and `graviteeio/apim-management-api` images are also published with `-alpine` tags, for example `4.13.4-alpine`, `4.13-alpine`, and `latest-alpine`, which point to the same images as the tags without a suffix. From the March 2027 release of APIM, the tags without a suffix of the new releases, `latest`, and `4` point to the Debian image. The 4.13.x releases keep Alpine Linux under their tags without a suffix. The June 2027 release stops publishing Alpine Linux images of these two components. To stay on Alpine Linux, use the `-alpine` tags. To move to Debian, use the `-debian` tags, which the APIM Helm chart already uses by default. The Debian image doesn't set `JAVA_HOME`, has its JRE in `/usr/lib/jvm/temurin-25-jre-<arch>` and its Java truststore in `/etc/ssl/certs/adoptium/cacerts`, and doesn't include `jattach`, `ps`, or `wget`. The Console and Developer Portal images aren't affected.

</details>


 
## Gravitee API Management 4.13.3 - November 6, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

* Solace endpoint cannot connect over TLS on the 4.13 FIPS image [#12018](https://github.com/gravitee-io/issues/issues/12018)
* Kafka OAUTHBEARER re-authentication never triggered by the Kafka client with OAuth2 plan [#12025](https://github.com/gravitee-io/issues/issues/12025)

**Other**

* 404 response body is truncated when http.errors\[404].message contains non-ASCII characters [#11764](https://github.com/gravitee-io/issues/issues/11764)
* Renaming an application deletes subscription metadata [#11949](https://github.com/gravitee-io/issues/issues/11949)
* Webhook entrypoint: a failed publish to the Dead Letter Queue is swallowed without an error log [#12012](https://github.com/gravitee-io/issues/issues/12012)
* Redis rate limit, quota, and spike arrest do not count calls from an organization flow [#12016](https://github.com/gravitee-io/issues/issues/12016)
* Management API on the 4.13 FIPS image crash-loops when federation is enabled [#12017](https://github.com/gravitee-io/issues/issues/12017)
* Alert editor stays 960px wide and clips the threshold-range row on large screens [#12020](https://github.com/gravitee-io/issues/issues/12020)
* Cloud connection on the 4.13 FIPS image cannot load its PKCS12 keystore [#12024](https://github.com/gravitee-io/issues/issues/12024)
* Azure Speech Service Websocket call fails with sec-websocket-protocol=USP header [#12027](https://github.com/gravitee-io/issues/issues/12027)
* \[APIM]\[Documentation] Cannot create root-level pages for v4 APIs (incl. homepage) – “Page parent not found” [#12029](https://github.com/gravitee-io/issues/issues/12029)
* Elasticsearch reporter drops every document, with a NullPointerException per document, when the ingest pipeline or an index template cannot be created at startup [#12037](https://github.com/gravitee-io/issues/issues/12037)
* Upgraders issues when deploying APIM with documentdb

</details>

<details>

<summary>Improvements</summary>

**Other**

* "Server unreachable" shown for Console log searches that succeed server-side (hardcoded 30s client timeout) [#11997](https://github.com/gravitee-io/issues/issues/11997)

</details>


 
## Gravitee API Management 4.13.2 - November 2, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* HTTP fetcher, Kafka console proxy and debug mode leak one Vert.x HttpClient per call [#11974](https://github.com/gravitee-io/issues/issues/11974)
* SSE event with multiline data not well formatted [#12001](https://github.com/gravitee-io/issues/issues/12001)
* API Traffic entrypoint response status and header are wrongly captured [#12002](https://github.com/gravitee-io/issues/issues/12002)

**Management API**

* MCP entrypoint: form-urlencoded bodies sent as JSON, conversion ignores form bodies and required request bodies, backend errors returned as successful results [#11950](https://github.com/gravitee-io/issues/issues/11950)

**Console**

* MCP entrypoint: form-urlencoded bodies sent as JSON, conversion ignores form bodies and required request bodies, backend errors returned as successful results [#11950](https://github.com/gravitee-io/issues/issues/11950)
* Custom/shared API key fields sometimes missing when creation a subscription from API [#11975](https://github.com/gravitee-io/issues/issues/11975)

**Event Stream Management**

* Kafka Gateway accepts client connections with no upper limit and OOMs into a cascade [#11995](https://github.com/gravitee-io/issues/issues/11995)
* Native Kafka gateway gives the load balancer no signal to stop routing new connections to a pod near capacity [#11996](https://github.com/gravitee-io/issues/issues/11996)

**AI Agent Management**

* MCP Studio: passthrough upstream auth doesn't forward the caller's token to HTTP tool backends [#11905](https://github.com/gravitee-io/issues/issues/11905)
* Classic console: saving an MCP Studio's HTTP tool endpoint deletes all its tools [#11906](https://github.com/gravitee-io/issues/issues/11906)
* Gamma Studio: Passthrough is missing for HTTP tool sources and Save tools clears it [#12011](https://github.com/gravitee-io/issues/issues/12011)

**Other**

* V4→V2 rollback refused by the plan check leaves the API half-converted, and the Console API list returns 500 for the whole environment [#11931](https://github.com/gravitee-io/issues/issues/11931)
* v4 HTTP proxy: a failover retry on a failure-condition match drops the request path, and the retried attempt is sent to next endpoint's bare target [#11959](https://github.com/gravitee-io/issues/issues/11959)
* subscription - PAUSED, RESUMED and CLOSED events do not carry the subscription id [#11973](https://github.com/gravitee-io/issues/issues/11973)
* Async rate-limit flush fails with Redis timeouts when many keys are pending [#11980](https://github.com/gravitee-io/issues/issues/11980)
* \[4.13] Management API returns HTTP 500 “Unknown dialect” when importing a v4 API that uses a policy whose schema declares JSON Schema 2019-09 [#11988](https://github.com/gravitee-io/issues/issues/11988)
* Policy Studio spins forever on MCP Studio APIs because mcp-studio is missing from the plugin list [#11999](https://github.com/gravitee-io/issues/issues/11999)
* Group: Primary_owner role transfer doesn't work [#12005](https://github.com/gravitee-io/issues/issues/12005)
* Dead Letter Queue (DLQ) not working for Webhook API [#12009](https://github.com/gravitee-io/issues/issues/12009)

</details>


 
## Gravitee API Management 4.13.1 - October 23, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* DCR application_type case-sensitive comparison causes WEB/NATIVE/BROWSER apps to be classified as SERVICE [#11230](https://github.com/gravitee-io/issues/issues/11230)

</details>


