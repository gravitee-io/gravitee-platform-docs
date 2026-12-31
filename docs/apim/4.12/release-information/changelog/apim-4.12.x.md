---
hidden: false
noIndex: false
---

# APIM 4.12.x
 
## Gravitee API Management 4.12.50 - December 31, 2026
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


 
## Gravitee API Management 4.12.49 - December 23, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

* Webhook entrypoint ignores http.readTimeout [#12142](https://github.com/gravitee-io/issues/issues/12142)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.48 - December 22, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* MCP Proxy wizard: Client ID and Client Secret look optional for an External Authorization Server, but creation fails without them [#12204](https://github.com/gravitee-io/issues/issues/12204)
* MCP Proxy forwards the client's trailing slash to the upstream MCP server [#12205](https://github.com/gravitee-io/issues/issues/12205)

**Other**

* Gateway: #request.remoteAddress ignores the PROXY protocol source address when metrics are enabled [#12113](https://github.com/gravitee-io/issues/issues/12113)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.47 - December 21, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* \[Gamma] Agent Management - Entrypoint shows the default value instead of the tag entrypoint [#12194](https://github.com/gravitee-io/issues/issues/12194)

**Other**

* Rolling upgrade from 4.12.x to 4.13.x never completes when rate limiting uses Hazelcast [#12145](https://github.com/gravitee-io/issues/issues/12145)
* V2 to V4 migration leaves the API partially migrated when the dynamic properties JOLT transformation is invalid [#12195](https://github.com/gravitee-io/issues/issues/12195)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.44 - December 16, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.43 - December 15, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Nginx portal config difference with IPV4_ONLY (no /next) [#12080](https://github.com/gravitee-io/issues/issues/12080)

**Event Stream Management**

* Webhook entrypoint forwards the Kafka record Host header and overrides the callback URL host [#12144](https://github.com/gravitee-io/issues/issues/12144)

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


 
## Gravitee API Management 4.12.42 - December 14, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* JS file missing from portal UI container image [#12055](https://github.com/gravitee-io/issues/issues/12055)
* The New Developer Portal drops the logo and favicon, and the Console theme editor stays blank, when a portal theme sets only the primary color. [#12079](https://github.com/gravitee-io/issues/issues/12079)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.41 - December 11, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* API score rulesets UI horizontal scroll bug [#11795](https://github.com/gravitee-io/issues/issues/11795)
* \[Gateway] Subscriptions of a deleted plan stay in the gateway memory and shared API keys get mapped to them, causing 401 “The subscription has expired” [#12093](https://github.com/gravitee-io/issues/issues/12093)
* Environment-level documentation import with auto-fetch creates a new copy of all imported pages on every auto-fetch run, leading to Management API OutOfMemoryError [#12117](https://github.com/gravitee-io/issues/issues/12117)
* Legacy v2 engine logs "Stream reset: 0" and "IllegalStateException: Response head already sent" at ERROR [#12134](https://github.com/gravitee-io/issues/issues/12134)
* DCR OAuth2 requests not using the configured HTTP proxy in Gravitee APIM Management API [#12157](https://github.com/gravitee-io/issues/issues/12157)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.40 - December 10, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* \[Gamma] 4.13.0-alpha.6: API Management / Platform Management modules never load ("isn't ready yet") — bundled modules 4.13.2 are built on React 18 (ReactCurrentOwner TypeError) [#11978](https://github.com/gravitee-io/issues/issues/11978)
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


 
## Gravitee API Management 4.12.39 - December 9, 2026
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


 
## Gravitee API Management 4.12.38 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Automation API: an API update wipes plan hrids, and a failed update leaves them null [#12135](https://github.com/gravitee-io/issues/issues/12135)

**AI Agent Management**

* Gamma JWT plans have no Client ID claim field for Agent Management Proxies [#12122](https://github.com/gravitee-io/issues/issues/12122)

**Other**

* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)
* cache-redis Sentinel mode authenticates to Sentinel as default with the data password [#12110](https://github.com/gravitee-io/issues/issues/12110)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.37 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* MCP entrypoint: tools/call with an unknown tool or invalid arguments answers a bare HTTP 500 instead of a JSON-RPC response [#12091](https://github.com/gravitee-io/issues/issues/12091)

**Other**

* Invalid Vault path returns 504 instead of error after deploy/restart [#12000](https://github.com/gravitee-io/issues/issues/12000)
* V4 HTTP proxy APIs return a truncated response body (HTTP 200) when endpoint Keep-Alive is disabled [#12030](https://github.com/gravitee-io/issues/issues/12030)
* Closing a PENDING API Product subscription fails with NullPointerException on JDBC [#12041](https://github.com/gravitee-io/issues/issues/12041)
* Deleting an application fails with HTTP 500 when one of its subscriptions has no API reference [#12074](https://github.com/gravitee-io/issues/issues/12074)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.36 - December 4, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Next Gen portal does not show an error when closing a subscription is forbidden [#11940](https://github.com/gravitee-io/issues/issues/11940)

**Other**

* Gamma dashboard line charts disappear when reduced motion is on [#12040](https://github.com/gravitee-io/issues/issues/12040)
* Async rate limit stays disabled until gateway restart when a request is dropped while waiting for the per-key lock [#12120](https://github.com/gravitee-io/issues/issues/12120)
* LLM Proxy duplicates Anthropic cache_control on a tool call and its result, causing HTTP 400 [#12153](https://github.com/gravitee-io/issues/issues/12153)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.12.35 - December 3, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Manual Refresh Needed to View "Authentication is required to view this folder" Folders After Login [#11933](https://github.com/gravitee-io/issues/issues/11933)
* Portal navigation editor accepts a whitespace-only title and loses the input on the server error [#11962](https://github.com/gravitee-io/issues/issues/11962)
* When new Developer Portal set as default, Console “Open Website” link opens a 404 page [#12039](https://github.com/gravitee-io/issues/issues/12039)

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


 
## Gravitee API Management 4.12.34 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

*  Pods crash when JWKS is unavailable [#12076](https://github.com/gravitee-io/issues/issues/12076)

**Other**

* Alert template "Automatically create this alert for every new API" is not applied to v4 APIs [#12031](https://github.com/gravitee-io/issues/issues/12031)
* Redis cache resource rejects "ssl": true from older API definitions [#12043](https://github.com/gravitee-io/issues/issues/12043)
* Gamma plan form never lists documentation pages as options for general conditions [#12045](https://github.com/gravitee-io/issues/issues/12045)
* API alert with RATE condition missing comparison is persisted despite a 500 and breaks the API alerts list [#12056](https://github.com/gravitee-io/issues/issues/12056)
* Federated API ingest does not set environmentId on plans: plan insert fails on JDBC, and plans are saved without an environment on MongoDB [#12090](https://github.com/gravitee-io/issues/issues/12090)
* Management API v1 OpenAPI spec: wrong 201 schema for POST /applications/{application}/certificates, and Date fields typed as date-time but sent as epoch millis [#12107](https://github.com/gravitee-io/issues/issues/12107)
* Console SSO login fails when console.authentication.expose.idToken is set to false [#12115](https://github.com/gravitee-io/issues/issues/12115)
* Policy Studio code editor text matches the background when reduced motion is on [#12119](https://github.com/gravitee-io/issues/issues/12119)

</details>

## Gravitee API Management 4.12.33 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.12.32 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements

</details>


 
## Gravitee API Management 4.12.31 - November 27, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Gateway: V2 endpoint health checks keep running with stale configuration after a deployed API is migrated to V4 (survive API stop/delete, until gateway restart) [#12096](https://github.com/gravitee-io/issues/issues/12096)
* GET /subscriptions always returns an empty list since the subscription list security fix [#12101](https://github.com/gravitee-io/issues/issues/12101)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.12.30 - November 26, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Switching pages keeps the previous page’s scroll position instead of opening at the top in New Developer Portal [#12022](https://github.com/gravitee-io/issues/issues/12022)

**AI Agent Management**

* MCP Studio: tools/call on API tools never returns structuredContent although tools/list advertises an outputSchema [#12035](https://github.com/gravitee-io/issues/issues/12035)

**Other**

* Shared API key rejected (401) on all gateways after an API redeploy when the key is linked to a CLOSED subscription on the same plan [#11958](https://github.com/gravitee-io/issues/issues/11958)
* Emulate v4 engine: rate-limit counters shared across flows when policies use the same key [#11991](https://github.com/gravitee-io/issues/issues/11991)
* V4 WebSocket proxy: backend frames larger than 64 KiB break the connection (client gets close code 400); backend-side frame limit ignores maxWebSocketFrameSize and is not configurable [#12032](https://github.com/gravitee-io/issues/issues/12032)
* Shared API key returns 401 after redeploy when a revoked key has the same value [#12081](https://github.com/gravitee-io/issues/issues/12081)

</details>


 
## Gravitee API Management 4.12.29 - November 20, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)

</details>


 
## Gravitee API Management 4.12.28 - November 19, 2026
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


 
## Gravitee API Management 4.12.27 - November 13, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic portal pages show "Page not found" on refresh or direct link when New Developer Portal is the default [#11854](https://github.com/gravitee-io/issues/issues/11854)
* Portal does not show an error when an application update uses a client ID that already exists [#11935](https://github.com/gravitee-io/issues/issues/11935)
* New Developer Portal: internal documentation links (absolute paths) return a 404 [#12003](https://github.com/gravitee-io/issues/issues/12003)
* AI Semantic Caching policy wipes the additional metrics reported by other policies [#12061](https://github.com/gravitee-io/issues/issues/12061)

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
* V4 health check: POST body not sent to the backend [#12023](https://github.com/gravitee-io/issues/issues/12023)
* Cloud connection on the 4.13 FIPS image cannot load its PKCS12 keystore [#12024](https://github.com/gravitee-io/issues/issues/12024)
* Azure Speech Service Websocket call fails with sec-websocket-protocol=USP header [#12027](https://github.com/gravitee-io/issues/issues/12027)
* \[APIM]\[Documentation] Cannot create root-level pages for v4 APIs (incl. homepage) – “Page parent not found” [#12029](https://github.com/gravitee-io/issues/issues/12029)
* Elasticsearch reporter drops every document, with a NullPointerException per document, when the ingest pipeline or an index template cannot be created at startup [#12037](https://github.com/gravitee-io/issues/issues/12037)
* OAS Validation (OAS 3.1) rejects query parameters declared via $ref as “Unexpected query parameters” [#12038](https://github.com/gravitee-io/issues/issues/12038)
* Policy Studio blocks Save on Avro JSON Transformation steps with a mapping turned off
* Gateway Redis cache never overwrites an entry, `containsKey` always returns false, and the cache's time to live is ignored
* Upgraders issues when deploying APIM with documentdb

</details>

<details>

<summary>Improvements</summary>

**Other**

* "Server unreachable" shown for Console log searches that succeed server-side (hardcoded 30s client timeout) [#11997](https://github.com/gravitee-io/issues/issues/11997)

</details>

<details>

<summary>Deprecations</summary>

**Docker images**

* Alpine Linux images of the Gateway and the Management API are deprecated. From 4.12.27, the `graviteeio/apim-gateway` and `graviteeio/apim-management-api` images are also published with `-alpine` tags, for example `4.12.27-alpine` and `4.12-alpine`, which point to the same images as the tags without a suffix. From the March 2027 release of APIM, the tags without a suffix of the new releases, `latest`, and `4` point to the Debian image. The 4.12.x releases keep Alpine Linux under their tags without a suffix. The June 2027 release stops publishing Alpine Linux images of these two components. To stay on Alpine Linux, use the `-alpine` tags. To move to Debian, use the `-debian` tags, which the APIM Helm chart already uses by default. The Debian image doesn't set `JAVA_HOME`, has its JRE in `/usr/lib/jvm/temurin-21-jre-<arch>` and its Java truststore in `/etc/ssl/certs/adoptium/cacerts`, and doesn't include `jattach`, `ps`, or `wget`. The Console and Developer Portal images aren't affected.

</details>


 
## Gravitee API Management 4.12.26 - November 2, 2026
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

**AI Agent Management**

* MCP Studio: passthrough upstream auth doesn't forward the caller's token to HTTP tool backends [#11905](https://github.com/gravitee-io/issues/issues/11905)
* Classic console: saving an MCP Studio's HTTP tool endpoint deletes all its tools [#11906](https://github.com/gravitee-io/issues/issues/11906)

**Other**

* V4→V2 rollback refused by the plan check leaves the API half-converted, and the Console API list returns 500 for the whole environment [#11931](https://github.com/gravitee-io/issues/issues/11931)
* v4 HTTP proxy: a failover retry on a failure-condition match drops the request path, and the retried attempt is sent to next endpoint's bare target [#11959](https://github.com/gravitee-io/issues/issues/11959)
* subscription - PAUSED, RESUMED and CLOSED events do not carry the subscription id [#11973](https://github.com/gravitee-io/issues/issues/11973)
* Async rate-limit flush fails with Redis timeouts when many keys are pending [#11980](https://github.com/gravitee-io/issues/issues/11980)
* Policy Studio spins forever on MCP Studio APIs because mcp-studio is missing from the plugin list [#11999](https://github.com/gravitee-io/issues/issues/11999)
* Group: Primary_owner role transfer doesn't work [#12005](https://github.com/gravitee-io/issues/issues/12005)
* Dead Letter Queue (DLQ) not working for Webhook API [#12009](https://github.com/gravitee-io/issues/issues/12009)

</details>


 
## Gravitee API Management 4.12.25 - October 23, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* DCR application_type case-sensitive comparison causes WEB/NATIVE/BROWSER apps to be classified as SERVICE [#11230](https://github.com/gravitee-io/issues/issues/11230)

</details>


 
## Gravitee API Management 4.12.24 - October 22, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Management API leaks closed Vert.x HttpClient and WebSocketClient instances until heap exhaustion [#11900](https://github.com/gravitee-io/issues/issues/11900)
* HTTP fetcher, Kafka console proxy and debug mode leak one Vert.x HttpClient per call [#11974](https://github.com/gravitee-io/issues/issues/11974)
* GitHub, GitLab and Bitbucket fetchers leak one Vert.x HttpClient per call [#11977](https://github.com/gravitee-io/issues/issues/11977)
* Gateway and Management API leak Vert.x HTTP and WebSocket clients on every API redeploy [#11983](https://github.com/gravitee-io/issues/issues/11983)

**Console**

* Duplicate items across Gravitee pagination pages [#11957](https://github.com/gravitee-io/issues/issues/11957)

**Event Stream Management**

* Dynamic properties not working on NATIVE (Kafka) API type [#11860](https://github.com/gravitee-io/issues/issues/11860)
* Kafka Mesh sends the first cluster’s credentials to every cluster [#11971](https://github.com/gravitee-io/issues/issues/11971)
* Gateway leaks one Vert.x HttpClient per failed JWKS fetch [#11972](https://github.com/gravitee-io/issues/issues/11972)

**AI Agent Management**

* MCP Studio: passthrough upstream auth doesn't forward the caller's token to HTTP tool backends [#11905](https://github.com/gravitee-io/issues/issues/11905)
* AIM leaks one Vert.x WebClient per AM management call [#11981](https://github.com/gravitee-io/issues/issues/11981)

**Other**

* Double slash after migration to V4 API [#11612](https://github.com/gravitee-io/issues/issues/11612)
* Gateway leaks one Vert.x NetClient per health check execution since 4.12 [#11715](https://github.com/gravitee-io/issues/issues/11715)
* Analytics engine: HTTP_METHOD filter fails with number_format_exception on v4 metrics [#11812](https://github.com/gravitee-io/issues/issues/11812)
* Gateway that shuts down cleanly is never marked STOPPED, stays UNKNOWN forever [#11882](https://github.com/gravitee-io/issues/issues/11882)
* APIM Gateway not reloading TLS certificate after cert-manager rotation [#11910](https://github.com/gravitee-io/issues/issues/11910)
* Console requires a client secret for an OIDC identity provider that the Management API accepts without one [#11911](https://github.com/gravitee-io/issues/issues/11911)
* Sharding Tag Persists on API preview After Deletion [#11923](https://github.com/gravitee-io/issues/issues/11923)
* Observability Logs search times out (HTTP 500) due to secondary request-ID sort on historical data [#11924](https://github.com/gravitee-io/issues/issues/11924)
* Broadcast Message not working [#11926](https://github.com/gravitee-io/issues/issues/11926)
* ConcurrentModificationException on Request Header Write [#11947](https://github.com/gravitee-io/issues/issues/11947)
* MCP: resource_metadata URL in 401 returns 404 when context path is not / [#11948](https://github.com/gravitee-io/issues/issues/11948)
* v4 metrics embed the request log: File and TCP reporters write payloads even when only OTel Logs is enabled [#11970](https://github.com/gravitee-io/issues/issues/11970)
* Webhook entrypoint leaks Vert.x HTTP clients on every subscription start [#11979](https://github.com/gravitee-io/issues/issues/11979)
* JsonSchemaForm: array field titles render as section headings
* Policy Studio actions menus show "Enabled" on disabled steps and flows

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Isolate Management API outbound HTTP clients per organization [#11956](https://github.com/gravitee-io/issues/issues/11956)

</details>


 
## Gravitee API Management 4.12.23 - October 14, 2026

 
## Gravitee API Management 4.12.22 - October 13, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Manage groups removes the primary-owner group from the API [#11891](https://github.com/gravitee-io/issues/issues/11891)
* Separate permission setting for group name and group details [#11920](https://github.com/gravitee-io/issues/issues/11920)

**Portal**

* Google Analytics issue [#11794](https://github.com/gravitee-io/issues/issues/11794)

**Other**

* OpenAPI Validation policy UI bug [#10817](https://github.com/gravitee-io/issues/issues/10817)
* Re: Réponse tronquée [#11799](https://github.com/gravitee-io/issues/issues/11799)
* V4 API import without plan validation stores a null plan and breaks the API list [#11922](https://github.com/gravitee-io/issues/issues/11922)
* Redoc Bug re-occurance  [#11925](https://github.com/gravitee-io/issues/issues/11925)
* V2 HTTP connector keeps its pool slot when the connection is canceled before the upstream request exists [#11941](https://github.com/gravitee-io/issues/issues/11941)
* Legacy (V2) gateway engine does not cancel the upstream connection when the client disconnects [#11942](https://github.com/gravitee-io/issues/issues/11942)
* Observing nullpointer errors and the gateways got restarted and traffic stopped [#11946](https://github.com/gravitee-io/issues/issues/11946)
* LLM proxy Policy Studio: the flow execution mode is empty and "Best match" cannot be saved

</details>

<details>

<summary>Improvements</summary>

**Other**

* Management API returns 400 for the whole request when any unrelated cookie contains non-ASCII characters, breaking Console and Developer Portal bootstrap [#11893](https://github.com/gravitee-io/issues/issues/11893)

</details>


 
## Gravitee API Management 4.12.21 - October 5, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Re-ingesting a federated API resets the visibility and placement of its documentation page [#11901](https://github.com/gravitee-io/issues/issues/11901)

**Portal**

* New Developer Portal: "Sign up" link still displayed when "Allow User Registration" is disabled [#11793](https://github.com/gravitee-io/issues/issues/11793)
* Sorting bug in the Portal API /apis/_search endpoint [#11830](https://github.com/gravitee-io/issues/issues/11830)
* Card Grid Never Adapts to Narrow Windows [#11863](https://github.com/gravitee-io/issues/issues/11863)

**AI Agent Management**

* Degraded GW because of thread block in LLM Proxy secret EL [#11852](https://github.com/gravitee-io/issues/issues/11852)

**Other**

* Add software_id support to Application CRD for DCR Client Templates [#11231](https://github.com/gravitee-io/issues/issues/11231)
* arm64 kubernetes-operator image ships amd64 binary [#11362](https://github.com/gravitee-io/issues/issues/11362)
* TCP reporter silently drops reports under backpressure (writeQueueFull) with no log [#11536](https://github.com/gravitee-io/issues/issues/11536)
* Transfer-Encoding: chunked incorrectly injected on outbound requests to HTTP/2 [#11548](https://github.com/gravitee-io/issues/issues/11548)
* Bundled metrics-reporter policy throws IncompatibleClassChangeError on APIM Gateway 4.12.11 [#11665](https://github.com/gravitee-io/issues/issues/11665)
* Gateway prometheus endpoint timeout doesn't recover [#11709](https://github.com/gravitee-io/issues/issues/11709)
* Group Primary Owner role is silently reset on SSO re-authentication when using "Computed during each user authentication" mapping. [#11710](https://github.com/gravitee-io/issues/issues/11710)
* How configure API v2 to propagate http request cancellation [#11761](https://github.com/gravitee-io/issues/issues/11761)
* Custom OpenAPI and AsyncAPI scoring rulesets both run on every documentation page [#11781](https://github.com/gravitee-io/issues/issues/11781)
* APIM discards the stored client_secret when a DCR update response omits it (RFC 7592 §2.2) [#11803](https://github.com/gravitee-io/issues/issues/11803)
* gravitee-policy-aws-lambda Setup work runs inside the first request and blocks the event loop [#11804](https://github.com/gravitee-io/issues/issues/11804)
* Degraded GW because of thread block [#11810](https://github.com/gravitee-io/issues/issues/11810)
* Analytics engine: HTTP_METHOD filter fails with number_format_exception on v4 metrics [#11812](https://github.com/gravitee-io/issues/issues/11812)
* Generate HTTP Signature 1.5.1 prepends a newline for empty payload and breaks HMAC vs 4.11 [#11827](https://github.com/gravitee-io/issues/issues/11827)
* Cannot change a group's API PRIMARY_OWNER member; guard counts APIs assigned to the group rather than owned by it [#11833](https://github.com/gravitee-io/issues/issues/11833)
* HTTP Callout Policy Errors Not Logged [#11836](https://github.com/gravitee-io/issues/issues/11836)
* API V4 websocket permessage-deflate [#11839](https://github.com/gravitee-io/issues/issues/11839)
* Gateway rejects client certificates during the TLS handshake for non-mTLS plans once an mTLS subscription is loaded on a shared listener (clientAuth: request) [#11845](https://github.com/gravitee-io/issues/issues/11845)
* nvalid Vault secret path causes gateway to hang and fail to become ready [#11847](https://github.com/gravitee-io/issues/issues/11847)
* Sharding Tag Uniqueness Validation Can Be Bypassed with Expression-based Key [#11849](https://github.com/gravitee-io/issues/issues/11849)
* Logs "Search in payload" returns 500 when the value contains `"` or `:` [#11856](https://github.com/gravitee-io/issues/issues/11856)
* Random Endpoint resolution failed [#11859](https://github.com/gravitee-io/issues/issues/11859)
* API Subscription Failure - ClassCastException during subscription processing [#11861](https://github.com/gravitee-io/issues/issues/11861)
* \[JDBC] Management API logs "Failed to update command" errors when several instances run (regression from #11644) [#11867](https://github.com/gravitee-io/issues/issues/11867)
* API as WebSocket proxy stopped to work [#11874](https://github.com/gravitee-io/issues/issues/11874)
* Kafka gateway: unbounded OAuth token call holds the LoginManager lock and stalls all connections [#11875](https://github.com/gravitee-io/issues/issues/11875)
* Console Debug evaluates resource secret EL before discovery, so Redis Cache AUTH fails [#11878](https://github.com/gravitee-io/issues/issues/11878)
* Multi-env gateway revokes SPG Vault secrets when the same crossId is deployed in another environment [#11879](https://github.com/gravitee-io/issues/issues/11879)
* Audit logs record system user instead of authenticated user [#11883](https://github.com/gravitee-io/issues/issues/11883)
* Dynamic #secrets.get() reference permanently denies all other keys after one missing-key lookup [#11884](https://github.com/gravitee-io/issues/issues/11884)
* HTTP/1.1 Connection Stalls after Rejected Upload [#11886](https://github.com/gravitee-io/issues/issues/11886)
* Reported gateway durations exclude the time spent dispatching the request [#11887](https://github.com/gravitee-io/issues/issues/11887)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Export V4 APIs groups using names  [#10949](https://github.com/gravitee-io/issues/issues/10949)

</details>


 
## Gravitee API Management 4.12.20 - September 21, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Streaming /responses silently terminated when model cannot be resolved — uncaught IllegalArgumentException in tokensHandling [#11770](https://github.com/gravitee-io/issues/issues/11770)

**Console**

* Add the path in the Traffic API (API V4) [#10815](https://github.com/gravitee-io/issues/issues/10815)
* Change Screen Resolution On APIM Console and settings menu goes white. [#11689](https://github.com/gravitee-io/issues/issues/11689)
* Analytics engine: HTTP_PATH filter queries the unpopulated "path" field and always matches nothing [#11813](https://github.com/gravitee-io/issues/issues/11813)

**Portal**

* Sorting bug in the Portal API /apis/_search endpoint [#11830](https://github.com/gravitee-io/issues/issues/11830)
* New Developer Portal: Markdown anchor links redirect to the homepage instead of scrolling to the section [#11840](https://github.com/gravitee-io/issues/issues/11840)

**Other**

* ILM policy not applied to event-metrics indices [#11705](https://github.com/gravitee-io/issues/issues/11705)
* A logging condition with a typo in it makes every request to the API fail with a 500 [#11732](https://github.com/gravitee-io/issues/issues/11732)
* Issue with Syncing between Replica when Distributed Sync is Enabled [#11742](https://github.com/gravitee-io/issues/issues/11742)
* JsonPath error java.lang.NoClassDefFoundError: Could not initialize class io.gravitee.el.spel.function.json.JsonPathFunction [#11765](https://github.com/gravitee-io/issues/issues/11765)
* API promotion still fails with DuplicateKeyException on apim_promotions after concurrent write conflict fix [#11775](https://github.com/gravitee-io/issues/issues/11775)
* Debug mode permanently skips an API on a Gateway after one incomplete debug [#11780](https://github.com/gravitee-io/issues/issues/11780)
* HTTP/2 large request uploads significantly slower than HTTP/1.1 through Gravitee Gateway [#11789](https://github.com/gravitee-io/issues/issues/11789)
* Data Logging Masking Policy – Header Masking Not Applied in Response Phase [#11791](https://github.com/gravitee-io/issues/issues/11791)
* Data Logging Masking Policy – Regex Causes Over-masking [#11792](https://github.com/gravitee-io/issues/issues/11792)
* Upgrade removes all API group assignments when a MongoDB collection prefix is configured (4.11.24, 4.12.14) [#11800](https://github.com/gravitee-io/issues/issues/11800)
* Per-API Health Check Alert Option Missing From Console UI [#11807](https://github.com/gravitee-io/issues/issues/11807)
* User role without Environment Documentation READ cannot save v2 API General Info after 4.12 [#11823](https://github.com/gravitee-io/issues/issues/11823)
* GeoIP Filtering policy 2.2.2 throws NoSuchMethodError on APIM 4.12 (pre-Vert.x-5 build) [#11824](https://github.com/gravitee-io/issues/issues/11824)
* 4.12.x still ships circuit-breaker 2.0.0: the APIM-15013 bump is shadowed by a duplicated pom property [#11825](https://github.com/gravitee-io/issues/issues/11825)
* A single failing auto-fetch page blocks auto-fetch for all other pages [#11829](https://github.com/gravitee-io/issues/issues/11829)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Stop reporting a truncated response when the backend delivered every byte it announced [#11844](https://github.com/gravitee-io/issues/issues/11844)

</details>


 
## Gravitee API Management 4.12.19 - September 7, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* LLM proxy: alias consistency validation makes shared aliases impossible to introduce on an existing endpoint group [#11762](https://github.com/gravitee-io/issues/issues/11762)

**Console**

* LLM proxy: alias consistency validation makes shared aliases impossible to introduce on an existing endpoint group [#11762](https://github.com/gravitee-io/issues/issues/11762)

**Other**

* Promoting APIs that exist in the target env causes subscription errors [#11398](https://github.com/gravitee-io/issues/issues/11398)
* Observability and Analytics sidebar navigation in console are broken [#11652](https://github.com/gravitee-io/issues/issues/11652)
* Dynamic routing intermittently builds the upstream path from the previous dynamic-routing policy's capture group [#11653](https://github.com/gravitee-io/issues/issues/11653)
* Groovy policy Internal Server Error [#11666](https://github.com/gravitee-io/issues/issues/11666)
* Read-only APIM roles cannot view organization policies without write access [#11743](https://github.com/gravitee-io/issues/issues/11743)
* Webhook / PUSH plan subscription fails during creation from Developer Portal [#11760](https://github.com/gravitee-io/issues/issues/11760)
* Use X-Forwarded-For header option is not displayed in the policy configuration form [#11763](https://github.com/gravitee-io/issues/issues/11763)
* OAS Validation policy rejects large JSON specifications because it parses them as YAML [#11772](https://github.com/gravitee-io/issues/issues/11772)
* Endpoint Group information not visibile [#11776](https://github.com/gravitee-io/issues/issues/11776)
* Organization users search with q= is still not stable across Management API instances [#11778](https://github.com/gravitee-io/issues/issues/11778)
* Console SSO breaks on upgrade: org IdP enabled=false now blocks organization login, with no migration and a portal-only UI label [#11779](https://github.com/gravitee-io/issues/issues/11779)
* API promotion workflow not working anymore [#11783](https://github.com/gravitee-io/issues/issues/11783)
* Kafka consumer is not released when a WebSocket client disconnects [#11814](https://github.com/gravitee-io/issues/issues/11814)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Webhook Logs: default none filter leads to unbounded search [#11746](https://github.com/gravitee-io/issues/issues/11746)

**Other**

* Kafka Gateway: allow a dedicated broker domain pattern for APIs backed by a Virtual Cluster [#11737](https://github.com/gravitee-io/issues/issues/11737)
* FreeMarker error logged on OpenAPI documentation pages containing ${...} in their content [#11744](https://github.com/gravitee-io/issues/issues/11744)

</details>


 
## Gravitee API Management 4.12.18 - August 31, 2026

{% hint style="warning" %}
There is a known issue with Console login in this version of APIM. The fix for [#11717](https://github.com/gravitee-io/issues/issues/11717) introduces a breaking change: the **Allow portal authentication to use this identity provider** toggle now also applies to Console login. An identity provider with that toggle turned off isn't listed on the Console login page, even when it's activated for the organization. Console login with that identity provider is rejected. If the **Show login form on management console** toggle is also turned off, the Console login page offers no way to log in.

**Workaround if you can still open the Console:** open the organization's **Authentication** page, click the identity provider, and turn on **Allow portal authentication to use this identity provider**. If the identity provider is also activated for an environment, it appears on that environment's Developer Portal login page until you turn the toggle off again after upgrading.

**Workaround if you can't open the Console:** sign in through Gravitee Cloud if your installation is connected to it. Otherwise, sign in with a local administrator account if the Console login form is shown. Then apply the workaround above. If neither is available, set `enabled` to `true` on that identity provider in the database, then sign in.

**Fix:** available in version 4.12.19, which scopes the toggle back to Developer Portal login. After you upgrade, turn **Allow portal authentication to use this identity provider** off again for Console-only SSO. To turn an identity provider off for the Console, deactivate it on the organization's **Authentication** list. Don't use the portal toggle for that.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Intermittent 502 / GATEWAY_CLIENT_CONNECTION_ERROR on keep-alive reuse when upstream closes connection (no silent retry) [#11702](https://github.com/gravitee-io/issues/issues/11702)

**Console**

* Organization-level Identity Provider (IdP) "Disable" toggle only hides UI element, remains active in backend [#11717](https://github.com/gravitee-io/issues/issues/11717). This fix changes Console login behavior. See the [warning above](#gravitee-api-management-4.12.18-august-31-2026).

**Portal**

* Developer Portal — "Featured banner" not displaying on 4.12.1 (worked on 4.9.2) [#11751](https://github.com/gravitee-io/issues/issues/11751)

**Event Stream Management**

* Kafka Gateway: DescribeCluster on a virtual cluster bootstrap connection never answers [#11758](https://github.com/gravitee-io/issues/issues/11758)
* Kafka Gateway: virtual cluster controllerId has two sources that diverge after a controller change [#11759](https://github.com/gravitee-io/issues/issues/11759)

**Other**

* Promotion on v4: Response template Status code set to 0 [#11605](https://github.com/gravitee-io/issues/issues/11605)
* JMS endpoint: JNDI initial context factory resolved via TCCL, ignoring plugins/ext/jms libraries [#11701](https://github.com/gravitee-io/issues/issues/11701)
* ClearTextUpgrade still defaults to true on new HTTP/1.1 endpoints [#11741](https://github.com/gravitee-io/issues/issues/11741)
* Webhook entrypoint: OAuth2 token request is sent using the absolute-form request line, and is rejected by intermediate proxies [#11745](https://github.com/gravitee-io/issues/issues/11745)
* Portal Next — login page not centered in Firefox [#11748](https://github.com/gravitee-io/issues/issues/11748)
* policy-circuit-breaker opens on a single call and ignores interrupted calls [#11767](https://github.com/gravitee-io/issues/issues/11767)
* Time-series analytics return buckets outside the requested window, shifting every point by one interval

</details>

<details>

<summary>Improvements</summary>

**Other**

* Support CORS configuration on LLM Proxy [#11699](https://github.com/gravitee-io/issues/issues/11699)

</details>


 
## Gravitee API Management 4.12.17 - August 21, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* analytics/facets APPLICATION COUNT sum ≠ analytics/measures COUNT (stable on closed months) [#11693](https://github.com/gravitee-io/issues/issues/11693)

**Other**

* High cardinality of APM data due to transaction.name including concrete path values and query params [#11673](https://github.com/gravitee-io/issues/issues/11673)
* Two dictionaries can share one runtime slot; removing either breaks the other until restart [#11674](https://github.com/gravitee-io/issues/issues/11674)
* Metadata block export after v4 migration [#11726](https://github.com/gravitee-io/issues/issues/11726)
* Rate Limit and Quota policies can be saved without a limit, causing every request to fail with a 500 [#11727](https://github.com/gravitee-io/issues/issues/11727)
* Issue | Error parsing request header [#11730](https://github.com/gravitee-io/issues/issues/11730)

</details>

<details>

<summary>Improvements</summary>

**Console**

* API Runtime Logs: default Period to Last 5 Minutes instead of None [#11739](https://github.com/gravitee-io/issues/issues/11739)

</details>


 
## Gravitee API Management 4.12.16 - August 18, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[V3 engine] X-Gravitee-Transaction-Id and X-Gravitee-Request-Id not set on gateway error responses (auth/IP-filter/quota) [#11657](https://github.com/gravitee-io/issues/issues/11657)

**Console**

* Console UI: Clicking any "Template to include" always opens the same template when multiple exist [#11711](https://github.com/gravitee-io/issues/issues/11711)

**Other**

* Terraform Drift [#11470](https://github.com/gravitee-io/issues/issues/11470)
* Domain pattern properties are not available in case of multiple domains used [#11660](https://github.com/gravitee-io/issues/issues/11660)
* Multiple applications can be created with the same client id [#11692](https://github.com/gravitee-io/issues/issues/11692)
* Nil pointer panic in subscription webhook when Application/API has no context defined [#11722](https://github.com/gravitee-io/issues/issues/11722)
* JMS endpoint: consumer never recovers after a broker connection loss, and IBM MQ auto-reconnect cannot be enabled as a workaround [#11731](https://github.com/gravitee-io/issues/issues/11731)
* Gateway leaks one Vert.x NetClient per health check execution since 4.12
* Registration email sent before approval, allowing pending users to set a password and then fail login
* API Score Evaluate fails when many custom rulesets are configured (works if rules are merged into fewer files)

</details>

<details>

<summary>Improvements</summary>

**Console**

* leave XSLT parameters unbound when their expression resolves to no value [#11738](https://github.com/gravitee-io/issues/issues/11738)

**Other**

* \[APIM] Creating a service account without `lastname` via mAPI fails        with 500 instead of 400 [#11685](https://github.com/gravitee-io/issues/issues/11685)
* Report the full upstream response time, so gateway latency reflects only gateway time [#11719](https://github.com/gravitee-io/issues/issues/11719)
* Report a streaming response cut short under its own error key, with a message that names the timeout responsible [#11735](https://github.com/gravitee-io/issues/issues/11735)

</details>


 
## Gravitee API Management 4.12.15 - August 12, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Native Kafka: dropping a record mid-fetch renumbers the offsets of the surviving records [#11714](https://github.com/gravitee-io/issues/issues/11714)

**Management API**

* MAPI v1 ApiConverter Incorrectly Deserializes V4 API Definitions, Causing Repeated Errors in Management API Logs [#11586](https://github.com/gravitee-io/issues/issues/11586)

**Other**

* API Key plan creation form pre-fills "API Key Header" with static "X-Gravitee-Api-Key" instead of the environment default [#11659](https://github.com/gravitee-io/issues/issues/11659)
* Native Kafka API — a deprecated keyless plan doesn't prevent publishing a secure plan (and breaks the gateway) [#11683](https://github.com/gravitee-io/issues/issues/11683)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Report the full upstream response time, so gateway latency reflects only gateway time [#11719](https://github.com/gravitee-io/issues/issues/11719)

</details>


 
## Gravitee API Management 4.12.14 - August 7, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Unable to update membership groups across multiple environments after upgrade [#11656](https://github.com/gravitee-io/issues/issues/11656)
* \[Gamma/AIM] LLM Proxy with provider OPEN_AI_COMPATIBLE shows no models — LlmRequestFormat enum is narrower than the llm-proxy connector's [#11677](https://github.com/gravitee-io/issues/issues/11677)
* No data on Observability dashboards for API_PUBLISHER [#11651](https://github.com/gravitee-io/issues/issues/11651)
* Reporting is disabled banner is always present [#11658](https://github.com/gravitee-io/issues/issues/11658)
* APIM 4.12.9 bundles pre-Vert.x-5 fetcher plugins (gitlab/github/bitbucket) → NoSuchMethodError on any fetcher-backed page write [#11667](https://github.com/gravitee-io/issues/issues/11667)


**Portal**

* Role permission are overlapping with environment [#11404](https://github.com/gravitee-io/issues/issues/11404)

**Other**

* Endpoint Health Check Dashboard raises an error in case of disabled ElasticSearch DB [#11530](https://github.com/gravitee-io/issues/issues/11530)
* API promotion fails with DuplicateKeyException on apim_promotions [#11591](https://github.com/gravitee-io/issues/issues/11591)
* PostgreSQL deadlock in JdbcCommandRepository.delete() during search indexer command cleanup [#11644](https://github.com/gravitee-io/issues/issues/11644)
* ApiEndpointWeightUpgrader fails to deserialize V4 Native APIs (InvalidTypeIdException: type id 'native') [#11662](https://github.com/gravitee-io/issues/issues/11662)
* Impossible to filter by deprecated plan into subscriptions list [#11663](https://github.com/gravitee-io/issues/issues/11663)
* RemoveDeletedGroupsFromApisUpgrader skipped because of incompatible database [#11668](https://github.com/gravitee-io/issues/issues/11668)
* Debug request fails without a Host header [#11670](https://github.com/gravitee-io/issues/issues/11670)
* Overview Total Requests can be lower than the count for a single entrypoint [#11695](https://github.com/gravitee-io/issues/issues/11695)

</details>


 
## Gravitee API Management 4.12.13 - July 31, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* The GW should return 405 Method Not Allowed on SSE GET request [#11682](https://github.com/gravitee-io/issues/issues/11682)

**Other**

* Webhook OAuth2 "Client Secret (Basic)" auth incorrectly URL-encodes Client ID/Secret before Base64, breaking credentials containing special characters [#11570](https://github.com/gravitee-io/issues/issues/11570)
* clearTextUpgrade Defaults to true with HTTP_1_1 on Newly Added Endpoints [#11598](https://github.com/gravitee-io/issues/issues/11598)
* Console Audit screen returns HTTP 500 — missing AUTHORIZATION_POLICY/AUTHORIZATION_ENTITY in repository Audit.AuditProperties enum [#11650](https://github.com/gravitee-io/issues/issues/11650)
* OAS Validation policy falsely rejects valid string parameters when schema uses top-level oneOf/anyOf without type (OAS 3.0 / Atlassian SRV path) [#11675](https://github.com/gravitee-io/issues/issues/11675)
* Console: Dictionary property edit dialog enforces 160-character limit (create has no limit) [#11680](https://github.com/gravitee-io/issues/issues/11680)

</details>


 
## Gravitee API Management 4.12.12 - July 28, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)
* Observability Requests widget is permanently filtered only to proxy APIs [#11636](https://github.com/gravitee-io/issues/issues/11636)

**Portal**

* Portal analytics/logs date filter unusable when browser language is not English [#11626](https://github.com/gravitee-io/issues/issues/11626)

**Other**

* Retry policy on legacy engine always throws error [#11671](https://github.com/gravitee-io/issues/issues/11671)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

**Portal**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

</details>


 
## Gravitee API Management 4.12.11 - July 22, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Redis resources cannot be disabled [#11407](https://github.com/gravitee-io/issues/issues/11407)

</details>


 
## Gravitee API Management 4.12.10 - July 21, 2026

{% hint style="warning" %}
There is a known issue with API synchronizations in this version of APIM. Upgrade to version 4.12.11+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Management API**

* \[API Product] HTTP 500 on batch update when API search returns duplicate IDs — Collectors.toMap without merge function [#11648](https://github.com/gravitee-io/issues/issues/11648)

**Other**

* Latency issue using redis rate-limit. [#11546](https://github.com/gravitee-io/issues/issues/11546)
* \[gravitee-policy-aws-lambda] 3.4.0 Upgrade Causing Blocked Thread Warnings and Potential Gateway Performance Impact [#11552](https://github.com/gravitee-io/issues/issues/11552)
* Overview dashboard does not respect role permissions [#11555](https://github.com/gravitee-io/issues/issues/11555)
* services.metrics.domains config silently ignored due to singular/plural key mismatch in VertxFactory [#11566](https://github.com/gravitee-io/issues/issues/11566)
* Unrecognized character escape ''' (code 39) when logging Webhook API [#11581](https://github.com/gravitee-io/issues/issues/11581)
* Portal exposes other user's subscription details to users without applications [#11584](https://github.com/gravitee-io/issues/issues/11584)
* Regression: V4 endpoint colon-in-relative-path returns 503 on 4.12.x (APIM-14220 not forward-ported) [#11620](https://github.com/gravitee-io/issues/issues/11620)
* Policy "Interrupt" in response flow [#11623](https://github.com/gravitee-io/issues/issues/11623)
* GW simple perf improvement [#11635](https://github.com/gravitee-io/issues/issues/11635)
* Documentation - Swagger viewing issue  [#11638](https://github.com/gravitee-io/issues/issues/11638)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* v4 HTTP proxy: configurable connection pool wait-queue size (all versions) and max connection lifetime (4.12+) [#11641](https://github.com/gravitee-io/issues/issues/11641)

**Management API**

* v4 HTTP proxy: configurable connection pool wait-queue size (all versions) and max connection lifetime (4.12+) [#11641](https://github.com/gravitee-io/issues/issues/11641)

**Console**

* Increase broadcast message character limit [#11515](https://github.com/gravitee-io/issues/issues/11515)

**Other**

* UI Clutterness in Debug Feature  [#11645](https://github.com/gravitee-io/issues/issues/11645)

</details>


 
## Gravitee API Management 4.12.9 - July 16, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* API list no longer shows when an API is out of sync [#11610](https://github.com/gravitee-io/issues/issues/11610)

**Other**

* EL Not Evaluated in List<CustomObject> Fields by ConfigurationEvaluatorProcessor [#11589](https://github.com/gravitee-io/issues/issues/11589)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Write OTEL trace ID in logs [#11609](https://github.com/gravitee-io/issues/issues/11609)
* Response templates: expose the analytics error detail via {#error.cause} [#11630](https://github.com/gravitee-io/issues/issues/11630)

</details>


 
## Gravitee API Management 4.12.8 - July 14, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* APIM -  Traffic Shadowing Policy giving status 0 [#11506](https://github.com/gravitee-io/issues/issues/11506)
* Support EL in the headers of MCP Proxy endpoint

</details>


 
## Gravitee API Management 4.12.7 - July 13, 2026
<details>

<summary>Improvements</summary>

**Gateway**

* Improve the GW performance (subscriptions cache improved) [#11627](https://github.com/gravitee-io/issues/issues/11627)

</details>


 
## Gravitee API Management 4.12.6 - July 11, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* SSE Messages Received Out of Order [#11587](https://github.com/gravitee-io/issues/issues/11587)
* Groovy error after upgrading from APIM 4.9.26 to 4.9.27 [#11625](https://github.com/gravitee-io/issues/issues/11625)

</details>


 
## Gravitee API Management 4.12.5 - July 9, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Rate limit silently bypassed on 4.11.16 (Redis: Connection is closed) [#11621](https://github.com/gravitee-io/issues/issues/11621)

**Console**

* Custom API Key header toggle is hidden in the console, blocking custom-header configuration on gateways < 4.11.1 [#11616](https://github.com/gravitee-io/issues/issues/11616)
* Groovy policy configuration form shows the wrong fields in the console [#11617](https://github.com/gravitee-io/issues/issues/11617)

**Other**

* MCP Studio: tools/call -> -32602 'Unknown tool' — tools-http endpoint connector loads 0 tools (4.12.0/4.12.1) [#11588](https://github.com/gravitee-io/issues/issues/11588)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* API Product - distributed sync enablement [#11579](https://github.com/gravitee-io/issues/issues/11579)

</details>


 
## Gravitee API Management 4.12.4 - July 7, 2026

 
## Gravitee API Management 4.12.3 - July 3, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Client abort does not release the http-proxy endpoint connection pool slot (v4 API) [#11596](https://github.com/gravitee-io/issues/issues/11596)

**Management API**

* Cannot save or import V4 HTTP proxy APIs with default SSL “None” configuration [#11593](https://github.com/gravitee-io/issues/issues/11593)
* DELETE API returns 500 instead of 404 when API doesn't exist - causes GKO reconcile loop [#11597](https://github.com/gravitee-io/issues/issues/11597)

</details>


 
## Gravitee API Management 4.12.2 - July 1, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Impossible to set a group admin [#11544](https://github.com/gravitee-io/issues/issues/11544)
* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Auto-scroll to created nav item [#11577](https://github.com/gravitee-io/issues/issues/11577)

</details>


 
## Gravitee API Management 4.12.1 - June 30, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* 2nd level menu on settings page is not full height [#11575](https://github.com/gravitee-io/issues/issues/11575)

**Other**

* Gateway Helm chart renders invalid gravitee.yml when Hazelcast cluster and Redis distributed sync are enabled [#11583](https://github.com/gravitee-io/issues/issues/11583)

</details>

