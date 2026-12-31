---
hidden: false
noIndex: false
description: The API Management 4.14 changelog lists the bug fixes in each patch release, with a link to the GitHub issue for every fix. Find the fixes in your release.
---

# APIM 4.14.x
 
## Gravitee API Management 4.14.19 - December 31, 2026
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


 
## Gravitee API Management 4.14.18 - December 23, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

* Webhook entrypoint ignores http.readTimeout [#12142](https://github.com/gravitee-io/issues/issues/12142)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.16 - December 21, 2026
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


 
## Gravitee API Management 4.14.15 - December 18, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* SSL options schema rejects a "None" trust store or key store saved with an empty type [#12199](https://github.com/gravitee-io/issues/issues/12199)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.14 - December 18, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* \[Helm] Gamma console base href not applied [#12178](https://github.com/gravitee-io/issues/issues/12178)
* \[Gamma] Console fails to start under a sub-path: constants.json requested from host root [#12180](https://github.com/gravitee-io/issues/issues/12180)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.13 - December 17, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* New Developer Portal: default homepage "Get started" button leads to a 404 (/guides) [#11894](https://github.com/gravitee-io/issues/issues/11894)
* Category text overhand [#12103](https://github.com/gravitee-io/issues/issues/12103)

**Other**

* Classic Console shows 0 subscribed events for API notifications inherited from a group [#12170](https://github.com/gravitee-io/issues/issues/12170)
* \[Gamma] Console fails to start under a sub-path: constants.json requested from host root [#12180](https://github.com/gravitee-io/issues/issues/12180)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.12 - December 16, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.10 - December 14, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* JS file missing from portal UI container image [#12055](https://github.com/gravitee-io/issues/issues/12055)
* The New Developer Portal drops the logo and favicon, and the Console theme editor stays blank, when a portal theme sets only the primary color. [#12079](https://github.com/gravitee-io/issues/issues/12079)
* Developer Portal: Swagger UI "Authorize" fails with TypeError: r is not a function when "Use PKCE with OAuth" is enabled [#12089](https://github.com/gravitee-io/issues/issues/12089)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.9 - December 11, 2026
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


 
## Gravitee API Management 4.14.7 - December 9, 2026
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


 
## Gravitee API Management 4.14.6 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Automation API: an API update wipes plan hrids, and a failed update leaves them null [#12135](https://github.com/gravitee-io/issues/issues/12135)

**AI Agent Management**

* LLM proxy detail returns "not found" for API members who are not the primary owner [#12121](https://github.com/gravitee-io/issues/issues/12121)
* Gamma JWT plans have no Client ID claim field for Agent Management Proxies [#12122](https://github.com/gravitee-io/issues/issues/12122)

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* V4 HTTP proxy APIs return a truncated response body (HTTP 200) when endpoint Keep-Alive is disabled [#12030](https://github.com/gravitee-io/issues/issues/12030)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)
* cache-redis Sentinel mode authenticates to Sentinel as default with the data password [#12110](https://github.com/gravitee-io/issues/issues/12110)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.5 - December 7, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* MCP entrypoint: tools/call with an unknown tool or invalid arguments answers a bare HTTP 500 instead of a JSON-RPC response [#12091](https://github.com/gravitee-io/issues/issues/12091)

**AI Agent Management**

* LLM Proxy: requests with a non-JSON body on unlisted OpenAI paths are rejected with 400 mapping_error instead of being forwarded (e.g. multipart POST /files) [#12105](https://github.com/gravitee-io/issues/issues/12105)

**Other**

* Invalid Vault path returns 504 instead of error after deploy/restart [#12000](https://github.com/gravitee-io/issues/issues/12000)
* Create API tool: an API documented only through Gamma API Proxy → Documentation is not offered as a tool source [#12066](https://github.com/gravitee-io/issues/issues/12066)
* Deleting an application fails with HTTP 500 when one of its subscriptions has no API reference [#12074](https://github.com/gravitee-io/issues/issues/12074)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.4 - December 4, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Deleting an API leaves its portal navigation entry published, shown as an empty node [#11963](https://github.com/gravitee-io/issues/issues/11963)

**Other**

* Gamma dashboard line charts disappear when reduced motion is on [#12040](https://github.com/gravitee-io/issues/issues/12040)
* Async rate limit stays disabled until gateway restart when a request is dropped while waiting for the per-key lock [#12120](https://github.com/gravitee-io/issues/issues/12120)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.14.3 - December 3, 2026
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
* Organization flows with sharding tags are ignored [#12015](https://github.com/gravitee-io/issues/issues/12015)
* Redis cache resource loses its host and connects to localhost after saving [#12042](https://github.com/gravitee-io/issues/issues/12042)
* \[Portal] API Product subscription breaks navigation (500 NPE) when user cannot see a PRIVATE API [#12044](https://github.com/gravitee-io/issues/issues/12044)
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


 
## Gravitee API Management 4.14.2 - December 1, 2026

{% hint style="info" %}
4.14.2 ships the fixes announced for 4.14.1. Because of a packaging error, 4.14.1 was built with the same core as 4.14.0 and does not include them. If you run 4.14.1, upgrade to 4.14.2.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Other**

* Automation API rejects flowExecution.mode: best-match produced by CRD export [#12008](https://github.com/gravitee-io/issues/issues/12008)

</details>

## Gravitee API Management 4.14.1 - December 1, 2026

{% hint style="warning" %}
Do not use 4.14.1. Because of a packaging error, it was built with the same core as 4.14.0 and contains none of the fixes planned for it. These fixes ship in 4.14.2.
{% endhint %}

## Gravitee API Management 4.14.0 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Management API leaks closed Vert.x HttpClient and WebSocketClient instances until heap exhaustion [#11900](https://github.com/gravitee-io/issues/issues/11900)
* HTTP fetcher, Kafka console proxy and debug mode leak one Vert.x HttpClient per call [#11974](https://github.com/gravitee-io/issues/issues/11974)
* GitHub, GitLab and Bitbucket fetchers leak one Vert.x HttpClient per call [#11977](https://github.com/gravitee-io/issues/issues/11977)
* Gateway and Management API leak Vert.x HTTP and WebSocket clients on every API redeploy [#11983](https://github.com/gravitee-io/issues/issues/11983)
* SSE event with multiline data not well formatted [#12001](https://github.com/gravitee-io/issues/issues/12001)
* API Traffic entrypoint response status and header are wrongly captured [#12002](https://github.com/gravitee-io/issues/issues/12002)

**Console**

* Duplicate items across Gravitee pagination pages [#11957](https://github.com/gravitee-io/issues/issues/11957)
* Custom/shared API key fields sometimes missing when creation a subscription from API [#11975](https://github.com/gravitee-io/issues/issues/11975)
* Console charts of the AngularJS screens (API analytics, dashboards) render with a black background since 4.13.6 [#12109](https://github.com/gravitee-io/issues/issues/12109)

**Portal**

* New Developer Portal: Markdown anchor links redirect to the homepage instead of scrolling to the section [#11840](https://github.com/gravitee-io/issues/issues/11840)
* Classic portal pages show "Page not found" on refresh or direct link when New Developer Portal is the default [#11854](https://github.com/gravitee-io/issues/issues/11854)
* Card Grid Never Adapts to Narrow Windows [#11863](https://github.com/gravitee-io/issues/issues/11863)
* Portal does not show an error when an application update uses a client ID that already exists [#11935](https://github.com/gravitee-io/issues/issues/11935)
* New Developer Portal: internal documentation links (absolute paths) return a 404 [#12003](https://github.com/gravitee-io/issues/issues/12003)
* Switching pages keeps the previous page’s scroll position instead of opening at the top in New Developer Portal [#12022](https://github.com/gravitee-io/issues/issues/12022)
* AI Semantic Caching policy wipes the additional metrics reported by other policies [#12061](https://github.com/gravitee-io/issues/issues/12061)
* JDBC rate-limit repository loses increments under concurrent requests [#12062](https://github.com/gravitee-io/issues/issues/12062)
* Classic Portal hides the client registration provider's error when it refuses an application's registration [#12072](https://github.com/gravitee-io/issues/issues/12072)

**Event Stream Management**

* Kafka Mesh sends the first cluster’s credentials to every cluster [#11971](https://github.com/gravitee-io/issues/issues/11971)
* Gateway leaks one Vert.x HttpClient per failed JWKS fetch [#11972](https://github.com/gravitee-io/issues/issues/11972)
* Kafka Gateway accepts client connections with no upper limit and OOMs into a cascade [#11995](https://github.com/gravitee-io/issues/issues/11995)
* Native Kafka gateway gives the load balancer no signal to stop routing new connections to a pod near capacity [#11996](https://github.com/gravitee-io/issues/issues/11996)
* Solace endpoint cannot connect over TLS on the 4.13 FIPS image [#12018](https://github.com/gravitee-io/issues/issues/12018)
* Kafka OAUTHBEARER re-authentication never triggered by the Kafka client with OAuth2 plan [#12025](https://github.com/gravitee-io/issues/issues/12025)
*  Pods crash when JWKS is unavailable [#12076](https://github.com/gravitee-io/issues/issues/12076)

**AI Agent Management**

* Classic console: saving an MCP Studio's HTTP tool endpoint deletes all its tools [#11906](https://github.com/gravitee-io/issues/issues/11906)
* AIM leaks one Vert.x WebClient per AM management call [#11981](https://github.com/gravitee-io/issues/issues/11981)
* Gamma Studio: Passthrough is missing for HTTP tool sources and Save tools clears it [#12011](https://github.com/gravitee-io/issues/issues/12011)
* MCP Studio: tools/call on API tools never returns structuredContent although tools/list advertises an outputSchema [#12035](https://github.com/gravitee-io/issues/issues/12035)

**Authorization Management**

* Console Reporter Settings and API Traffic render empty for AuthZEN (AUTHZ) APIs [#11796](https://github.com/gravitee-io/issues/issues/11796)
* Authz leaks one Vert.x WebClient per AM user sync run [#11986](https://github.com/gravitee-io/issues/issues/11986)
* AuthZ 'visual' option can not be selected due to overlapping with 'deployed' tag [#12047](https://github.com/gravitee-io/issues/issues/12047)

**Other**

* RabbitMQ with consumer and producer works incorrect [#9861](https://github.com/gravitee-io/issues/issues/9861)
* OpenAPI Validation policy UI bug [#10817](https://github.com/gravitee-io/issues/issues/10817)
* DCR application_type case-sensitive comparison causes WEB/NATIVE/BROWSER apps to be classified as SERVICE [#11230](https://github.com/gravitee-io/issues/issues/11230)
* OAuth 2.0 IDP support template expressions in group mapping values for dynamic group assignment [#11238](https://github.com/gravitee-io/issues/issues/11238)
* Transfer-Encoding: chunked incorrectly injected on outbound requests to HTTP/2 [#11548](https://github.com/gravitee-io/issues/issues/11548)
* Double slash after migration to V4 API [#11612](https://github.com/gravitee-io/issues/issues/11612)
* Bundled metrics-reporter policy throws IncompatibleClassChangeError on APIM Gateway 4.12.11 [#11665](https://github.com/gravitee-io/issues/issues/11665)
* Gateway prometheus endpoint timeout doesn't recover [#11709](https://github.com/gravitee-io/issues/issues/11709)
* Group Primary Owner role is silently reset on SSO re-authentication when using "Computed during each user authentication" mapping. [#11710](https://github.com/gravitee-io/issues/issues/11710)
* Gateway leaks one Vert.x NetClient per health check execution since 4.12 [#11715](https://github.com/gravitee-io/issues/issues/11715)
* How configure API v2 to propagate http request cancellation [#11761](https://github.com/gravitee-io/issues/issues/11761)
* 404 response body is truncated when http.errors\[404].message contains non-ASCII characters [#11764](https://github.com/gravitee-io/issues/issues/11764)
* Custom OpenAPI and AsyncAPI scoring rulesets both run on every documentation page [#11781](https://github.com/gravitee-io/issues/issues/11781)
* Upgrade removes all API group assignments when a MongoDB collection prefix is configured (4.11.24, 4.12.14) [#11800](https://github.com/gravitee-io/issues/issues/11800)
* APIM discards the stored client_secret when a DCR update response omits it (RFC 7592 §2.2) [#11803](https://github.com/gravitee-io/issues/issues/11803)
* gravitee-policy-aws-lambda Setup work runs inside the first request and blocks the event loop [#11804](https://github.com/gravitee-io/issues/issues/11804)
* Degraded GW because of thread block [#11810](https://github.com/gravitee-io/issues/issues/11810)
* API V4 websocket permessage-deflate [#11839](https://github.com/gravitee-io/issues/issues/11839)
* nvalid Vault secret path causes gateway to hang and fail to become ready [#11847](https://github.com/gravitee-io/issues/issues/11847)
* Sharding Tag Uniqueness Validation Can Be Bypassed with Expression-based Key [#11849](https://github.com/gravitee-io/issues/issues/11849)
* Logs "Search in payload" returns 500 when the value contains `"` or `:` [#11856](https://github.com/gravitee-io/issues/issues/11856)
* Random Endpoint resolution failed [#11859](https://github.com/gravitee-io/issues/issues/11859)
* API Subscription Failure - ClassCastException during subscription processing [#11861](https://github.com/gravitee-io/issues/issues/11861)
* \[JDBC] Management API logs "Failed to update command" errors when several instances run (regression from #11644) [#11867](https://github.com/gravitee-io/issues/issues/11867)
* Kafka gateway: unbounded OAuth token call holds the LoginManager lock and stalls all connections [#11875](https://github.com/gravitee-io/issues/issues/11875)
* Console Debug evaluates resource secret EL before discovery, so Redis Cache AUTH fails [#11878](https://github.com/gravitee-io/issues/issues/11878)
* Multi-env gateway revokes SPG Vault secrets when the same crossId is deployed in another environment [#11879](https://github.com/gravitee-io/issues/issues/11879)
* Gateway that shuts down cleanly is never marked STOPPED, stays UNKNOWN forever [#11882](https://github.com/gravitee-io/issues/issues/11882)
* Audit logs record system user instead of authenticated user [#11883](https://github.com/gravitee-io/issues/issues/11883)
* Dynamic #secrets.get() reference permanently denies all other keys after one missing-key lookup [#11884](https://github.com/gravitee-io/issues/issues/11884)
* HTTP/1.1 Connection Stalls after Rejected Upload [#11886](https://github.com/gravitee-io/issues/issues/11886)
* APIM Gateway not reloading TLS certificate after cert-manager rotation [#11910](https://github.com/gravitee-io/issues/issues/11910)
* Console requires a client secret for an OIDC identity provider that the Management API accepts without one [#11911](https://github.com/gravitee-io/issues/issues/11911)
* V4 API import without plan validation stores a null plan and breaks the API list [#11922](https://github.com/gravitee-io/issues/issues/11922)
* Sharding Tag Persists on API preview After Deletion [#11923](https://github.com/gravitee-io/issues/issues/11923)
* Observability Logs search times out (HTTP 500) due to secondary request-ID sort on historical data [#11924](https://github.com/gravitee-io/issues/issues/11924)
* Broadcast Message not working [#11926](https://github.com/gravitee-io/issues/issues/11926)
* V4→V2 rollback refused by the plan check leaves the API half-converted, and the Console API list returns 500 for the whole environment [#11931](https://github.com/gravitee-io/issues/issues/11931)
* V2 HTTP connector keeps its pool slot when the connection is canceled before the upstream request exists [#11941](https://github.com/gravitee-io/issues/issues/11941)
* Legacy (V2) gateway engine does not cancel the upstream connection when the client disconnects [#11942](https://github.com/gravitee-io/issues/issues/11942)
* Observing nullpointer errors and the gateways got restarted and traffic stopped [#11946](https://github.com/gravitee-io/issues/issues/11946)
* ConcurrentModificationException on Request Header Write [#11947](https://github.com/gravitee-io/issues/issues/11947)
* MCP: resource_metadata URL in 401 returns 404 when context path is not / [#11948](https://github.com/gravitee-io/issues/issues/11948)
* Renaming an application deletes subscription metadata [#11949](https://github.com/gravitee-io/issues/issues/11949)
* Shared API key rejected (401) on all gateways after an API redeploy when the key is linked to a CLOSED subscription on the same plan [#11958](https://github.com/gravitee-io/issues/issues/11958)
* v4 HTTP proxy: a failover retry on a failure-condition match drops the request path, and the retried attempt is sent to next endpoint's bare target [#11959](https://github.com/gravitee-io/issues/issues/11959)
* v4 metrics embed the request log: File and TCP reporters write payloads even when only OTel Logs is enabled [#11970](https://github.com/gravitee-io/issues/issues/11970)
* subscription - PAUSED, RESUMED and CLOSED events do not carry the subscription id [#11973](https://github.com/gravitee-io/issues/issues/11973)
* \[Gamma] 4.13.0-alpha.6: API Management / Platform Management modules never load ("isn't ready yet") — bundled modules 4.13.2 are built on React 18 (ReactCurrentOwner TypeError) [#11978](https://github.com/gravitee-io/issues/issues/11978)
* Webhook entrypoint leaks Vert.x HTTP clients on every subscription start [#11979](https://github.com/gravitee-io/issues/issues/11979)
* Async rate-limit flush fails with Redis timeouts when many keys are pending [#11980](https://github.com/gravitee-io/issues/issues/11980)
* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* \[4.13] Management API returns HTTP 500 “Unknown dialect” when importing a v4 API that uses a policy whose schema declares JSON Schema 2019-09 [#11988](https://github.com/gravitee-io/issues/issues/11988)
* Emulate v4 engine: rate-limit counters shared across flows when policies use the same key [#11991](https://github.com/gravitee-io/issues/issues/11991)
* Policy Studio spins forever on MCP Studio APIs because mcp-studio is missing from the plugin list [#11999](https://github.com/gravitee-io/issues/issues/11999)
* Group: Primary_owner role transfer doesn't work [#12005](https://github.com/gravitee-io/issues/issues/12005)
* Dead Letter Queue (DLQ) not working for Webhook API [#12009](https://github.com/gravitee-io/issues/issues/12009)
* Redis rate limit, quota, and spike arrest do not count calls from an organization flow [#12016](https://github.com/gravitee-io/issues/issues/12016)
* Alert editor stays 960px wide and clips the threshold-range row on large screens [#12020](https://github.com/gravitee-io/issues/issues/12020)
* V4 health check: POST body not sent to the backend [#12023](https://github.com/gravitee-io/issues/issues/12023)
* Azure Speech Service Websocket call fails with sec-websocket-protocol=USP header [#12027](https://github.com/gravitee-io/issues/issues/12027)
* \[APIM]\[Documentation] Cannot create root-level pages for v4 APIs (incl. homepage) – “Page parent not found” [#12029](https://github.com/gravitee-io/issues/issues/12029)
* Alert template "Automatically create this alert for every new API" is not applied to v4 APIs [#12031](https://github.com/gravitee-io/issues/issues/12031)
* V4 WebSocket proxy: backend frames larger than 64 KiB break the connection (client gets close code 400); backend-side frame limit ignores maxWebSocketFrameSize and is not configurable [#12032](https://github.com/gravitee-io/issues/issues/12032)
* Elasticsearch reporter drops every document, with a NullPointerException per document, when the ingest pipeline or an index template cannot be created at startup [#12037](https://github.com/gravitee-io/issues/issues/12037)
* OAS Validation (OAS 3.1) rejects query parameters declared via $ref as “Unexpected query parameters” [#12038](https://github.com/gravitee-io/issues/issues/12038)
* Redis cache resource rejects "ssl": true from older API definitions [#12043](https://github.com/gravitee-io/issues/issues/12043)
* Gamma plan form never lists documentation pages as options for general conditions [#12045](https://github.com/gravitee-io/issues/issues/12045)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* V4 HTTP health check: default values (assertion, thresholds, overrideEndpointPath) no longer applied when omitted, so endpoints are always marked down (4.13 regression) [#12048](https://github.com/gravitee-io/issues/issues/12048)
* Upgrade failure on graviteeio-apim-rest-api-4x (4.13.1 to 4.13.3) due to false version detection in preinstall script [#12054](https://github.com/gravitee-io/issues/issues/12054)
* API alert with RATE condition missing comparison is persisted despite a 500 and breaks the API alerts list [#12056](https://github.com/gravitee-io/issues/issues/12056)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* Elasticsearch reporter silently loses documents that Elasticsearch rejects or cannot receive: no retry, no log, no dropped count [#12078](https://github.com/gravitee-io/issues/issues/12078)
* Shared API key returns 401 after redeploy when a revoked key has the same value [#12081](https://github.com/gravitee-io/issues/issues/12081)
* GitHub fetcher imports files larger than 1 MB as empty content [#12083](https://github.com/gravitee-io/issues/issues/12083)
* API “Sharding tags” page lists tags the user is not allowed to use (Classic console and Gamma) [#12085](https://github.com/gravitee-io/issues/issues/12085)
* Federated API ingest does not set environmentId on plans: plan insert fails on JDBC, and plans are saved without an environment on MongoDB [#12090](https://github.com/gravitee-io/issues/issues/12090)
* Gateway: V2 endpoint health checks keep running with stale configuration after a deployed API is migrated to V4 (survive API stop/delete, until gateway restart) [#12096](https://github.com/gravitee-io/issues/issues/12096)
* Management API v1 OpenAPI spec: wrong 201 schema for POST /applications/{application}/certificates, and Date fields typed as date-time but sent as epoch millis [#12107](https://github.com/gravitee-io/issues/issues/12107)
* Console SSO login fails when console.authentication.expose.idToken is set to false [#12115](https://github.com/gravitee-io/issues/issues/12115)
* Policy Studio code editor text matches the background when reduced motion is on [#12119](https://github.com/gravitee-io/issues/issues/12119)
* Policy Studio: a policy added from the catalog is sometimes saved with no configuration at all, unlike Particles
* the "Cache name" list of the Cache policy does not show the API's cache resources
* Policy Studio: new Avro to Protobuf step with inline schemas can't be saved
* Policy Studio cannot save an Avro to Protobuf step that uses a Schema Registry
* Policy Studio blocks Save on Avro JSON Transformation steps with a mapping turned off
* JsonSchemaForm: array field titles render as section headings
* Policy Studio actions menus show "Enabled" on disabled steps and flows
* Upgraders issues when deploying APIM with documentdb

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Optimize gateway-sync SubscriptionFetcher: env-prefix index and cursor pagination [#11432](https://github.com/gravitee-io/issues/issues/11432)
* Optimize gateway-sync ApiKeyFetcher + ApiKeyAppender: cursor pagination (mirror of APIM-14087) [#11474](https://github.com/gravitee-io/issues/issues/11474)
* Isolate Management API outbound HTTP clients per organization [#11956](https://github.com/gravitee-io/issues/issues/11956)

**Management API**

* Export V4 APIs groups using names  [#10949](https://github.com/gravitee-io/issues/issues/10949)

**Other**

* Move Helm chart kafka.secured to kafka.probe.secured [#11572](https://github.com/gravitee-io/issues/issues/11572)
* "Server unreachable" shown for Console log searches that succeed server-side (hardcoded 30s client timeout) [#11997](https://github.com/gravitee-io/issues/issues/11997)
* \[helm] Support DaemonSet as gateway workload type [#12086](https://github.com/gravitee-io/issues/issues/12086)

</details>


