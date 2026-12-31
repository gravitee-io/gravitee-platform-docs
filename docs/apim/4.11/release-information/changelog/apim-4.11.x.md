# APIM 4.11.x
 
## Gravitee API Management 4.11.56 - December 31, 2026
<details>

<summary>Bug Fixes</summary>

**AI Agent Management**

* LLM Proxy: round robin stops alternating when "Force next endpoint on failure" is enabled

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.55 - December 23, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.54 - December 22, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.53 - December 21, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Rolling upgrade from 4.12.x to 4.13.x never completes when rate limiting uses Hazelcast [#12145](https://github.com/gravitee-io/issues/issues/12145)
* V2 to V4 migration leaves the API partially migrated when the dynamic properties JOLT transformation is invalid [#12195](https://github.com/gravitee-io/issues/issues/12195)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.52 - December 18, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.51 - December 18, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* New Developer Portal: default homepage "Get started" button leads to a 404 (/guides) [#11894](https://github.com/gravitee-io/issues/issues/11894)

**Other**

* Classic Console shows 0 subscribed events for API notifications inherited from a group [#12170](https://github.com/gravitee-io/issues/issues/12170)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.50 - December 16, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.49 - December 15, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Nginx portal config difference with IPV4_ONLY (no /next) [#12080](https://github.com/gravitee-io/issues/issues/12080)

**Other**

* GitLab fetcher can’t fetch files whose path contains a space [#12004](https://github.com/gravitee-io/issues/issues/12004)
* \[Gateway] Subscriptions of a deleted plan stay in the gateway memory and shared API keys get mapped to them, causing 401 “The subscription has expired” [#12093](https://github.com/gravitee-io/issues/issues/12093)
* JDBC - application Domain, picture and background are emptied when upgrading from 4.8.11 to 4.13.x [#12171](https://github.com/gravitee-io/issues/issues/12171)
* Rejecting a promotion fails while parsing the API definition version [#12172](https://github.com/gravitee-io/issues/issues/12172)
* Gateway loses an environment HTTP domain when the CP re-saves the same host; context-path APIs 404 until restart [#12173](https://github.com/gravitee-io/issues/issues/12173)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.48 - December 14, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* JS file missing from portal UI container image [#12055](https://github.com/gravitee-io/issues/issues/12055)
* The New Developer Portal drops the logo and favicon, and the Console theme editor stays blank, when a portal theme sets only the primary color. [#12079](https://github.com/gravitee-io/issues/issues/12079)

**Event Stream Management**

* Webhook entrypoint forwards the Kafka record Host header and overrides the callback URL host [#12144](https://github.com/gravitee-io/issues/issues/12144)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.47 - December 11, 2026
<details>

<summary>Bug Fixes</summary>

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


 
## Gravitee API Management 4.11.46 - December 10, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* APIM Console / Management API fails with large API definition: Cannot read properties of null (reading 'pagination') [#12123](https://github.com/gravitee-io/issues/issues/12123)
* v2 API Logs: HTTP Status filter has no 499, and shows empty when opened from Overview with a 499 filter [#12139](https://github.com/gravitee-io/issues/issues/12139)
* Tracing: a policy without a condition reports another instance's condition and "executed" flag

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.45 - December 9, 2026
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


 
## Gravitee API Management 4.11.44 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* MCP entrypoint: tools/call with an unknown tool or invalid arguments answers a bare HTTP 500 instead of a JSON-RPC response [#12091](https://github.com/gravitee-io/issues/issues/12091)

**Management API**

* Automation API: an API update wipes plan hrids, and a failed update leaves them null [#12135](https://github.com/gravitee-io/issues/issues/12135)

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* Deleting an application fails with HTTP 500 when one of its subscriptions has no API reference [#12074](https://github.com/gravitee-io/issues/issues/12074)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.43 - December 7, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* MCP entrypoint: tools/call with an unknown tool or invalid arguments answers a bare HTTP 500 instead of a JSON-RPC response [#12091](https://github.com/gravitee-io/issues/issues/12091)

**Other**

* Invalid Vault path returns 504 instead of error after deploy/restart [#12000](https://github.com/gravitee-io/issues/issues/12000)
* Deleting an application fails with HTTP 500 when one of its subscriptions has no API reference [#12074](https://github.com/gravitee-io/issues/issues/12074)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.42 - December 4, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Next Gen portal does not show an error when closing a subscription is forbidden [#11940](https://github.com/gravitee-io/issues/issues/11940)

**Other**

* Async rate limit stays disabled until gateway restart when a request is dropped while waiting for the per-key lock [#12120](https://github.com/gravitee-io/issues/issues/12120)
* LLM Proxy duplicates Anthropic cache_control on a tool call and its result, causing HTTP 400 [#12153](https://github.com/gravitee-io/issues/issues/12153)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.11.41 - December 3, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Manual Refresh Needed to View "Authentication is required to view this folder" Folders After Login [#11933](https://github.com/gravitee-io/issues/issues/11933)
* Portal navigation editor accepts a whitespace-only title and loses the input on the server error [#11962](https://github.com/gravitee-io/issues/issues/11962)
* When new Developer Portal set as default, Console “Open Website” link opens a 404 page [#12039](https://github.com/gravitee-io/issues/issues/12039)

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* notifiers.webhook.whitelist does not restrict API Notification webhooks [#11993](https://github.com/gravitee-io/issues/issues/11993)
* \[Portal] API Product subscription breaks navigation (500 NPE) when user cannot see a PRIVATE API [#12044](https://github.com/gravitee-io/issues/issues/12044)
* Subscriber is not emailed when their subscription is accepted or rejected (additional recipients are dropped in NotifierServiceImpl) [#12051](https://github.com/gravitee-io/issues/issues/12051)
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


 
## Gravitee API Management 4.11.40 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

*  Pods crash when JWKS is unavailable [#12076](https://github.com/gravitee-io/issues/issues/12076)

**Other**

* Emulate v4 engine: rate-limit counters shared across flows when policies use the same key [#11991](https://github.com/gravitee-io/issues/issues/11991)
* Alert template "Automatically create this alert for every new API" is not applied to v4 APIs [#12031](https://github.com/gravitee-io/issues/issues/12031)
* API alert with RATE condition missing comparison is persisted despite a 500 and breaks the API alerts list [#12056](https://github.com/gravitee-io/issues/issues/12056)
* Federated API ingest does not set environmentId on plans: plan insert fails on JDBC, and plans are saved without an environment on MongoDB [#12090](https://github.com/gravitee-io/issues/issues/12090)
* Management API v1 OpenAPI spec: wrong 201 schema for POST /applications/{application}/certificates, and Date fields typed as date-time but sent as epoch millis [#12107](https://github.com/gravitee-io/issues/issues/12107)
* Console SSO login fails when console.authentication.expose.idToken is set to false [#12115](https://github.com/gravitee-io/issues/issues/12115)

</details>


 
## Gravitee API Management 4.11.39 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.11.38 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.11.37 - November 27, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Gateway: V2 endpoint health checks keep running with stale configuration after a deployed API is migrated to V4 (survive API stop/delete, until gateway restart) [#12096](https://github.com/gravitee-io/issues/issues/12096)
* GET /subscriptions always returns an empty list since the subscription list security fix [#12101](https://github.com/gravitee-io/issues/issues/12101)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.11.36 - November 26, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Switching pages keeps the previous page’s scroll position instead of opening at the top in New Developer Portal [#12022](https://github.com/gravitee-io/issues/issues/12022)

**Other**

* Shared API key rejected (401) on all gateways after an API redeploy when the key is linked to a CLOSED subscription on the same plan [#11958](https://github.com/gravitee-io/issues/issues/11958)
* Shared API key returns 401 after redeploy when a revoked key has the same value [#12081](https://github.com/gravitee-io/issues/issues/12081)

</details>


 
## Gravitee API Management 4.11.35 - November 20, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)

</details>


 
## Gravitee API Management 4.11.34 - November 19, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic Portal hides the client registration provider's error when it refuses an application's registration [#12072](https://github.com/gravitee-io/issues/issues/12072)

**Other**

* Elasticsearch reporter silently loses documents that Elasticsearch rejects or cannot receive: no retry, no log, no dropped count [#12078](https://github.com/gravitee-io/issues/issues/12078)
* GitHub fetcher imports files larger than 1 MB as empty content [#12083](https://github.com/gravitee-io/issues/issues/12083)
* API “Sharding tags” page lists tags the user is not allowed to use (Classic console and Gamma) [#12085](https://github.com/gravitee-io/issues/issues/12085)

</details>


 
## Gravitee API Management 4.11.33 - November 13, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic portal pages show "Page not found" on refresh or direct link when New Developer Portal is the default [#11854](https://github.com/gravitee-io/issues/issues/11854)
* Portal does not show an error when an application update uses a client ID that already exists [#11935](https://github.com/gravitee-io/issues/issues/11935)
* New Developer Portal: internal documentation links (absolute paths) return a 404 [#12003](https://github.com/gravitee-io/issues/issues/12003)

**Event Stream Management**

* Kafka OAUTHBEARER re-authentication never triggered by the Kafka client with OAuth2 plan [#12025](https://github.com/gravitee-io/issues/issues/12025)

**Other**

* 404 response body is truncated when http.errors\[404].message contains non-ASCII characters [#11764](https://github.com/gravitee-io/issues/issues/11764)
* Renaming an application deletes subscription metadata [#11949](https://github.com/gravitee-io/issues/issues/11949)
* Webhook entrypoint: a failed publish to the Dead Letter Queue is swallowed without an error log [#12012](https://github.com/gravitee-io/issues/issues/12012)
* Alert editor stays 960px wide and clips the threshold-range row on large screens [#12020](https://github.com/gravitee-io/issues/issues/12020)
* V4 health check: POST body not sent to the backend [#12023](https://github.com/gravitee-io/issues/issues/12023)
* Azure Speech Service Websocket call fails with sec-websocket-protocol=USP header [#12027](https://github.com/gravitee-io/issues/issues/12027)
* \[APIM]\[Documentation] Cannot create root-level pages for v4 APIs (incl. homepage) – “Page parent not found” [#12029](https://github.com/gravitee-io/issues/issues/12029)
* Elasticsearch reporter drops every document, with a NullPointerException per document, when the ingest pipeline or an index template cannot be created at startup [#12037](https://github.com/gravitee-io/issues/issues/12037)
* OAS Validation (OAS 3.1) rejects query parameters declared via $ref as “Unexpected query parameters” [#12038](https://github.com/gravitee-io/issues/issues/12038)
* Upgraders issues when deploying APIM with documentdb

</details>

<details>

<summary>Improvements</summary>

**Other**

* "Server unreachable" shown for Console log searches that succeed server-side (hardcoded 30s client timeout) [#11997](https://github.com/gravitee-io/issues/issues/11997)

</details>


 
## Gravitee API Management 4.11.32 - November 2, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* SSE event with multiline data not well formatted [#12001](https://github.com/gravitee-io/issues/issues/12001)
* API Traffic entrypoint response status and header are wrongly captured [#12002](https://github.com/gravitee-io/issues/issues/12002)

**Management API**

* MCP entrypoint: form-urlencoded bodies sent as JSON, conversion ignores form bodies and required request bodies, backend errors returned as successful results [#11950](https://github.com/gravitee-io/issues/issues/11950)

**Console**

* MCP entrypoint: form-urlencoded bodies sent as JSON, conversion ignores form bodies and required request bodies, backend errors returned as successful results [#11950](https://github.com/gravitee-io/issues/issues/11950)
* Custom/shared API key fields sometimes missing when creation a subscription from API [#11975](https://github.com/gravitee-io/issues/issues/11975)

**Other**

* V4→V2 rollback refused by the plan check leaves the API half-converted, and the Console API list returns 500 for the whole environment [#11931](https://github.com/gravitee-io/issues/issues/11931)
* v4 HTTP proxy: a failover retry on a failure-condition match drops the request path, and the retried attempt is sent to next endpoint's bare target [#11959](https://github.com/gravitee-io/issues/issues/11959)
* subscription - PAUSED, RESUMED and CLOSED events do not carry the subscription id [#11973](https://github.com/gravitee-io/issues/issues/11973)
* Async rate-limit flush fails with Redis timeouts when many keys are pending [#11980](https://github.com/gravitee-io/issues/issues/11980)
* Group: Primary_owner role transfer doesn't work [#12005](https://github.com/gravitee-io/issues/issues/12005)
* Dead Letter Queue (DLQ) not working for Webhook API [#12009](https://github.com/gravitee-io/issues/issues/12009)

</details>


 
## Gravitee API Management 4.11.31 - October 23, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Duplicate items across Gravitee pagination pages [#11957](https://github.com/gravitee-io/issues/issues/11957)

**Other**

* DCR application_type case-sensitive comparison causes WEB/NATIVE/BROWSER apps to be classified as SERVICE [#11230](https://github.com/gravitee-io/issues/issues/11230)
* Double slash after migration to V4 API [#11612](https://github.com/gravitee-io/issues/issues/11612)
* APIM Gateway not reloading TLS certificate after cert-manager rotation [#11910](https://github.com/gravitee-io/issues/issues/11910)
* Console requires a client secret for an OIDC identity provider that the Management API accepts without one [#11911](https://github.com/gravitee-io/issues/issues/11911)
* Broadcast Message not working [#11926](https://github.com/gravitee-io/issues/issues/11926)

</details>


 
## Gravitee API Management 4.11.30 - October 14, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Manage groups removes the primary-owner group from the API [#11891](https://github.com/gravitee-io/issues/issues/11891)
* Separate permission setting for group name and group details [#11920](https://github.com/gravitee-io/issues/issues/11920)

**Portal**

* Google Analytics issue [#11794](https://github.com/gravitee-io/issues/issues/11794)
* New Developer Portal: Markdown anchor links redirect to the homepage instead of scrolling to the section [#11840](https://github.com/gravitee-io/issues/issues/11840)

**Other**

* OpenAPI Validation policy UI bug [#10817](https://github.com/gravitee-io/issues/issues/10817)
* Gateway that shuts down cleanly is never marked STOPPED, stays UNKNOWN forever [#11882](https://github.com/gravitee-io/issues/issues/11882)
* V4 API import without plan validation stores a null plan and breaks the API list [#11922](https://github.com/gravitee-io/issues/issues/11922)
* V2 HTTP connector keeps its pool slot when the connection is canceled before the upstream request exists [#11941](https://github.com/gravitee-io/issues/issues/11941)
* Legacy (V2) gateway engine does not cancel the upstream connection when the client disconnects [#11942](https://github.com/gravitee-io/issues/issues/11942)
* Observing nullpointer errors and the gateways got restarted and traffic stopped [#11946](https://github.com/gravitee-io/issues/issues/11946)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Management API returns 400 for the whole request when any unrelated cookie contains non-ASCII characters, breaking Console and Developer Portal bootstrap [#11893](https://github.com/gravitee-io/issues/issues/11893)

</details>


 
## Gravitee API Management 4.11.29 - October 5, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* New Developer Portal: "Sign up" link still displayed when "Allow User Registration" is disabled [#11793](https://github.com/gravitee-io/issues/issues/11793)
* Sorting bug in the Portal API /apis/_search endpoint [#11830](https://github.com/gravitee-io/issues/issues/11830)
* Card Grid Never Adapts to Narrow Windows [#11863](https://github.com/gravitee-io/issues/issues/11863)

**Other**

* arm64 kubernetes-operator image ships amd64 binary [#11362](https://github.com/gravitee-io/issues/issues/11362)
* Transfer-Encoding: chunked incorrectly injected on outbound requests to HTTP/2 [#11548](https://github.com/gravitee-io/issues/issues/11548)
* Gateway prometheus endpoint timeout doesn't recover [#11709](https://github.com/gravitee-io/issues/issues/11709)
* Group Primary Owner role is silently reset on SSO re-authentication when using "Computed during each user authentication" mapping. [#11710](https://github.com/gravitee-io/issues/issues/11710)
* How configure API v2 to propagate http request cancellation [#11761](https://github.com/gravitee-io/issues/issues/11761)
* API promotion fails when documentation contains shell scripts [#11768](https://github.com/gravitee-io/issues/issues/11768)
* Custom OpenAPI and AsyncAPI scoring rulesets both run on every documentation page [#11781](https://github.com/gravitee-io/issues/issues/11781)
* APIM discards the stored client_secret when a DCR update response omits it (RFC 7592 §2.2) [#11803](https://github.com/gravitee-io/issues/issues/11803)
* gravitee-policy-aws-lambda Setup work runs inside the first request and blocks the event loop [#11804](https://github.com/gravitee-io/issues/issues/11804)
* Degraded GW because of thread block [#11810](https://github.com/gravitee-io/issues/issues/11810)
* Analytics engine: HTTP_METHOD filter fails with number_format_exception on v4 metrics [#11812](https://github.com/gravitee-io/issues/issues/11812)
* Cannot change a group's API PRIMARY_OWNER member; guard counts APIs assigned to the group rather than owned by it [#11833](https://github.com/gravitee-io/issues/issues/11833)
* API V4 websocket permessage-deflate [#11839](https://github.com/gravitee-io/issues/issues/11839)
* Gateway rejects client certificates during the TLS handshake for non-mTLS plans once an mTLS subscription is loaded on a shared listener (clientAuth: request) [#11845](https://github.com/gravitee-io/issues/issues/11845)
* nvalid Vault secret path causes gateway to hang and fail to become ready [#11847](https://github.com/gravitee-io/issues/issues/11847)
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

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Export V4 APIs groups using names  [#10949](https://github.com/gravitee-io/issues/issues/10949)

</details>


 
## Gravitee API Management 4.11.28 - September 21, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Streaming /responses silently terminated when model cannot be resolved — uncaught IllegalArgumentException in tokensHandling [#11770](https://github.com/gravitee-io/issues/issues/11770)

**Console**

* Add the path in the Traffic API (API V4) [#10815](https://github.com/gravitee-io/issues/issues/10815)
* Analytics engine: HTTP_PATH filter queries the unpopulated "path" field and always matches nothing [#11813](https://github.com/gravitee-io/issues/issues/11813)

**Other**

* ILM policy not applied to event-metrics indices [#11705](https://github.com/gravitee-io/issues/issues/11705)
* A logging condition with a typo in it makes every request to the API fail with a 500 [#11732](https://github.com/gravitee-io/issues/issues/11732)
* Issue with Syncing between Replica when Distributed Sync is Enabled [#11742](https://github.com/gravitee-io/issues/issues/11742)
* JsonPath error java.lang.NoClassDefFoundError: Could not initialize class io.gravitee.el.spel.function.json.JsonPathFunction [#11765](https://github.com/gravitee-io/issues/issues/11765)
* API promotion still fails with DuplicateKeyException on apim_promotions after concurrent write conflict fix [#11775](https://github.com/gravitee-io/issues/issues/11775)
* Endpoint Group information not visibile [#11776](https://github.com/gravitee-io/issues/issues/11776)
* Debug mode permanently skips an API on a Gateway after one incomplete debug [#11780](https://github.com/gravitee-io/issues/issues/11780)
* HTTP/2 large request uploads significantly slower than HTTP/1.1 through Gravitee Gateway [#11789](https://github.com/gravitee-io/issues/issues/11789)
* Data Logging Masking Policy – Header Masking Not Applied in Response Phase [#11791](https://github.com/gravitee-io/issues/issues/11791)
* Data Logging Masking Policy – Regex Causes Over-masking [#11792](https://github.com/gravitee-io/issues/issues/11792)
* Upgrade removes all API group assignments when a MongoDB collection prefix is configured (4.11.24, 4.12.14) [#11800](https://github.com/gravitee-io/issues/issues/11800)
* Per-API Health Check Alert Option Missing From Console UI [#11807](https://github.com/gravitee-io/issues/issues/11807)
* A single failing auto-fetch page blocks auto-fetch for all other pages [#11829](https://github.com/gravitee-io/issues/issues/11829)

</details>


 
## Gravitee API Management 4.11.27 - September 7, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Promoting APIs that exist in the target env causes subscription errors [#11398](https://github.com/gravitee-io/issues/issues/11398)
* Observability and Analytics sidebar navigation in console are broken [#11652](https://github.com/gravitee-io/issues/issues/11652)
* Dynamic routing intermittently builds the upstream path from the previous dynamic-routing policy's capture group [#11653](https://github.com/gravitee-io/issues/issues/11653)
* Read-only APIM roles cannot view organization policies without write access [#11743](https://github.com/gravitee-io/issues/issues/11743)
* Use X-Forwarded-For header option is not displayed in the policy configuration form [#11763](https://github.com/gravitee-io/issues/issues/11763)
* OAS Validation policy rejects large JSON specifications because it parses them as YAML [#11772](https://github.com/gravitee-io/issues/issues/11772)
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

* FreeMarker error logged on OpenAPI documentation pages containing ${...} in their content [#11744](https://github.com/gravitee-io/issues/issues/11744)

</details>


 
## Gravitee API Management 4.11.26 - August 31, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Intermittent 502 / GATEWAY_CLIENT_CONNECTION_ERROR on keep-alive reuse when upstream closes connection (no silent retry) [#11702](https://github.com/gravitee-io/issues/issues/11702)

**Console**

* Organization-level Identity Provider (IdP) "Disable" toggle only hides UI element, remains active in backend [#11717](https://github.com/gravitee-io/issues/issues/11717)

**Portal**

* Developer Portal — "Featured banner" not displaying on 4.12.1 (worked on 4.9.2) [#11751](https://github.com/gravitee-io/issues/issues/11751)

**Other**

* Promotion on v4: Response template Status code set to 0 [#11605](https://github.com/gravitee-io/issues/issues/11605)
* JMS endpoint: JNDI initial context factory resolved via TCCL, ignoring plugins/ext/jms libraries [#11701](https://github.com/gravitee-io/issues/issues/11701)
* ClearTextUpgrade still defaults to true on new HTTP/1.1 endpoints [#11741](https://github.com/gravitee-io/issues/issues/11741)
* Webhook entrypoint: OAuth2 token request is sent using the absolute-form request line, and is rejected by intermediate proxies [#11745](https://github.com/gravitee-io/issues/issues/11745)
* Portal Next — login page not centered in Firefox [#11748](https://github.com/gravitee-io/issues/issues/11748)
* Time-series analytics return buckets outside the requested window, shifting every point by one interval

</details>


 
## Gravitee API Management 4.11.25 - August 21, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[V3 engine] X-Gravitee-Transaction-Id and X-Gravitee-Request-Id not set on gateway error responses (auth/IP-filter/quota) [#11657](https://github.com/gravitee-io/issues/issues/11657)
* Native Kafka: dropping a record mid-fetch renumbers the offsets of the surviving records [#11714](https://github.com/gravitee-io/issues/issues/11714)

**Console**

* analytics/facets APPLICATION COUNT sum ≠ analytics/measures COUNT (stable on closed months) [#11693](https://github.com/gravitee-io/issues/issues/11693)
* Console UI: Clicking any "Template to include" always opens the same template when multiple exist [#11711](https://github.com/gravitee-io/issues/issues/11711)

**Other**

* Terraform Drift [#11470](https://github.com/gravitee-io/issues/issues/11470)
* GET /applications endpoint slow after upgrade to 4.11.x [#11516](https://github.com/gravitee-io/issues/issues/11516)
* High cardinality of APM data due to transaction.name including concrete path values and query params [#11673](https://github.com/gravitee-io/issues/issues/11673)
* Two dictionaries can share one runtime slot; removing either breaks the other until restart [#11674](https://github.com/gravitee-io/issues/issues/11674)
* Multiple applications can be created with the same client id [#11692](https://github.com/gravitee-io/issues/issues/11692)
* kafka-acl 3.0.2 causes gateway OOM: ACL matching structure rebuilt per Kafka connection instead of shared [#11706](https://github.com/gravitee-io/issues/issues/11706)
* Nil pointer panic in subscription webhook when Application/API has no context defined [#11722](https://github.com/gravitee-io/issues/issues/11722)
* Metadata block export after v4 migration [#11726](https://github.com/gravitee-io/issues/issues/11726)
* JMS endpoint: consumer never recovers after a broker connection loss, and IBM MQ auto-reconnect cannot be enabled as a workaround [#11731](https://github.com/gravitee-io/issues/issues/11731)
* Registration email sent before approval, allowing pending users to set a password and then fail login

</details>

<details>

<summary>Improvements</summary>

**Console**

* leave XSLT parameters unbound when their expression resolves to no value [#11738](https://github.com/gravitee-io/issues/issues/11738)
* API Runtime Logs: default Period to Last 5 Minutes instead of None [#11739](https://github.com/gravitee-io/issues/issues/11739)

**Other**

* \[APIM] Creating a service account without `lastname` via mAPI fails        with 500 instead of 400 [#11685](https://github.com/gravitee-io/issues/issues/11685)

</details>


 
## Gravitee API Management 4.11.24 - August 7, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* The GW should return 405 Method Not Allowed on SSE GET request [#11682](https://github.com/gravitee-io/issues/issues/11682)

**Management API**

* MAPI v1 ApiConverter Incorrectly Deserializes V4 API Definitions, Causing Repeated Errors in Management API Logs [#11586](https://github.com/gravitee-io/issues/issues/11586)

**Console**

* Unable to update membership groups across multiple environments after upgrade [#11656](https://github.com/gravitee-io/issues/issues/11656)

**Portal**

* Role permission are overlapping with environment [#11404](https://github.com/gravitee-io/issues/issues/11404)

**Other**

* Endpoint Health Check Dashboard raises an error in case of disabled ElasticSearch DB [#11530](https://github.com/gravitee-io/issues/issues/11530)
* Webhook OAuth2 "Client Secret (Basic)" auth incorrectly URL-encodes Client ID/Secret before Base64, breaking credentials containing special characters [#11570](https://github.com/gravitee-io/issues/issues/11570)
* API promotion fails with DuplicateKeyException on apim_promotions [#11591](https://github.com/gravitee-io/issues/issues/11591)
* clearTextUpgrade Defaults to true with HTTP_1_1 on Newly Added Endpoints [#11598](https://github.com/gravitee-io/issues/issues/11598)
* api-key 6.0: null securityDefinition ignores global custom header; multi API-Key plans return misleading 401 [#11619](https://github.com/gravitee-io/issues/issues/11619)
* PostgreSQL deadlock in JdbcCommandRepository.delete() during search indexer command cleanup [#11644](https://github.com/gravitee-io/issues/issues/11644)
* ApiEndpointWeightUpgrader fails to deserialize V4 Native APIs (InvalidTypeIdException: type id 'native') [#11662](https://github.com/gravitee-io/issues/issues/11662)
* Impossible to filter by deprecated plan into subscriptions list [#11663](https://github.com/gravitee-io/issues/issues/11663)
* RemoveDeletedGroupsFromApisUpgrader skipped because of incompatible database [#11668](https://github.com/gravitee-io/issues/issues/11668)
* OAS Validation policy falsely rejects valid string parameters when schema uses top-level oneOf/anyOf without type (OAS 3.0 / Atlassian SRV path) [#11675](https://github.com/gravitee-io/issues/issues/11675)
* Console: Dictionary property edit dialog enforces 160-character limit (create has no limit) [#11680](https://github.com/gravitee-io/issues/issues/11680)

</details>


 
## Gravitee API Management 4.11.23 - July 28, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)
* Observability Requests widget is permanently filtered only to proxy APIs [#11636](https://github.com/gravitee-io/issues/issues/11636)

**Portal**

* Portal analytics/logs date filter unusable when browser language is not English [#11626](https://github.com/gravitee-io/issues/issues/11626)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

**Portal**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

</details>


 
## Gravitee API Management 4.11.22 - July 22, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Redis resources cannot be disabled [#11407](https://github.com/gravitee-io/issues/issues/11407)

</details>


 
## Gravitee API Management 4.11.21 - July 21, 2026

{% hint style="warning" %}
There is a known issue with API synchronizations in this version of APIM. Upgrade to version 4.11.22+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Management API**

* \[API Product] HTTP 500 on batch update when API search returns duplicate IDs — Collectors.toMap without merge function [#11648](https://github.com/gravitee-io/issues/issues/11648)

**Console**

* API list no longer shows when an API is out of sync [#11610](https://github.com/gravitee-io/issues/issues/11610)

**Other**

* Datadog Reporter - Missing nodehost tags  [#11537](https://github.com/gravitee-io/issues/issues/11537)
* Latency issue using redis rate-limit. [#11546](https://github.com/gravitee-io/issues/issues/11546)
* \[gravitee-policy-aws-lambda] 3.4.0 Upgrade Causing Blocked Thread Warnings and Potential Gateway Performance Impact [#11552](https://github.com/gravitee-io/issues/issues/11552)
* Overview dashboard does not respect role permissions [#11555](https://github.com/gravitee-io/issues/issues/11555)
* Unrecognized character escape ''' (code 39) when logging Webhook API [#11581](https://github.com/gravitee-io/issues/issues/11581)
* Portal exposes other user's subscription details to users without applications [#11584](https://github.com/gravitee-io/issues/issues/11584)
* EL Not Evaluated in List<CustomObject> Fields by ConfigurationEvaluatorProcessor [#11589](https://github.com/gravitee-io/issues/issues/11589)
* Policy "Interrupt" in response flow [#11623](https://github.com/gravitee-io/issues/issues/11623)
* GW simple perf improvement [#11635](https://github.com/gravitee-io/issues/issues/11635)
* Documentation - Swagger viewing issue  [#11638](https://github.com/gravitee-io/issues/issues/11638)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Response templates: expose the analytics error detail via {#error.cause} [#11630](https://github.com/gravitee-io/issues/issues/11630)
* v4 HTTP proxy: configurable connection pool wait-queue size (all versions) and max connection lifetime (4.12+) [#11641](https://github.com/gravitee-io/issues/issues/11641)

**Management API**

* v4 HTTP proxy: configurable connection pool wait-queue size (all versions) and max connection lifetime (4.12+) [#11641](https://github.com/gravitee-io/issues/issues/11641)

**Console**

* Increase broadcast message character limit [#11515](https://github.com/gravitee-io/issues/issues/11515)

**Other**

* UI Clutterness in Debug Feature  [#11645](https://github.com/gravitee-io/issues/issues/11645)

</details>


 
## Gravitee API Management 4.11.20 - July 14, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* APIM -  Traffic Shadowing Policy giving status 0 [#11506](https://github.com/gravitee-io/issues/issues/11506)
* Support EL in the headers of MCP Proxy endpoint

</details>


 
## Gravitee API Management 4.11.19 - July 13, 2026
<details>

<summary>Improvements</summary>

**Gateway**

* Improve Gateway performance (subscriptions cache improved) [#11627](https://github.com/gravitee-io/issues/issues/11627)

</details>


 
## Gravitee API Management 4.11.18 - July 11, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* SSE Messages Received Out of Order [#11587](https://github.com/gravitee-io/issues/issues/11587)
* Groovy error after upgrading from APIM 4.9.26 to 4.9.27 [#11625](https://github.com/gravitee-io/issues/issues/11625)

</details>


 
## Gravitee API Management 4.11.17 - July 9, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Rate limit silently bypassed on 4.11.16 (Redis: Connection is closed) [#11621](https://github.com/gravitee-io/issues/issues/11621)

</details>


 
## Gravitee API Management 4.11.16 - July 8, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Custom API Key header toggle is hidden in the console, blocking custom-header configuration on gateways < 4.11.1 [#11616](https://github.com/gravitee-io/issues/issues/11616)
* Groovy policy configuration form shows the wrong fields in the console [#11617](https://github.com/gravitee-io/issues/issues/11617)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* API Product - distributed sync enablement [#11579](https://github.com/gravitee-io/issues/issues/11579)

</details>


 
## Gravitee API Management 4.11.15 - July 3, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Client abort does not release the http-proxy endpoint connection pool slot (v4 API) [#11596](https://github.com/gravitee-io/issues/issues/11596)

**Management API**

* DELETE API returns 500 instead of 404 when API doesn't exist - causes GKO reconcile loop [#11597](https://github.com/gravitee-io/issues/issues/11597)

</details>


 
## Gravitee API Management 4.11.14 - July 1, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway requestTimeout ignored in helm charts [#11500](https://github.com/gravitee-io/issues/issues/11500)
* #request.xmlContent on malformed XML blocks the Vert.x event loop (sanitizeContent infinite loop) [#11522](https://github.com/gravitee-io/issues/issues/11522)

**Console**

* Impossible to set a group admin [#11544](https://github.com/gravitee-io/issues/issues/11544)
* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)
* Certificate expire date time is missing [#11559](https://github.com/gravitee-io/issues/issues/11559)

**Other**

* Long version number breaks the layout in the Developer Portal [#11364](https://github.com/gravitee-io/issues/issues/11364)
* Traffic shadowing does not work with failover for v2 APIs [#11477](https://github.com/gravitee-io/issues/issues/11477)
* Cannot edit existing subscription in developer portal for API with a custom subscription form [#11563](https://github.com/gravitee-io/issues/issues/11563)

</details>


 
## Gravitee API Management 4.11.13 - June 25, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway with LLM proxy API deployed won't start  [#11574](https://github.com/gravitee-io/issues/issues/11574)

</details>


 
## Gravitee API Management 4.11.12 - June 24, 2026

{% hint style="warning" %}
There is a known issue with LLM Proxy APIs in this version of APIM. If you have at least an LLM Proxy API deployed to your Gateway, do not upgrade to this version of APIM. Upgrade to version 4.11.13+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Console**

* Debug mode selects SaaS gateway instead of hybrid gateway when API has a sharding tag [#11533](https://github.com/gravitee-io/issues/issues/11533)

**Other**

* Dynamic Routing redirect rules broken  [#11571](https://github.com/gravitee-io/issues/issues/11571)

</details>


 
## Gravitee API Management 4.11.11 - June 20, 2026

{% hint style="warning" %}
There is a known issue with the flows in this version of APIM. Do not upgrade to this version of APIM. Upgrade to version 4.11.13+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Produce OpenTelemetry server spans [#11046](https://github.com/gravitee-io/issues/issues/11046)
* Disable external entities on the EL xmlContent XMLInputFactory (XXE hardening) [#11527](https://github.com/gravitee-io/issues/issues/11527)
* ClassCastException in reactive contextual logging when ATTR_REQUEST_METHOD is set to HttpMethod by rest-to-soap policy [#11532](https://github.com/gravitee-io/issues/issues/11532)

**Console**

* Use default scopes for OpenID Connect identity providers [#11322](https://github.com/gravitee-io/issues/issues/11322)
* Debug Mode Trailing Slash Behavior – Clarification [#11428](https://github.com/gravitee-io/issues/issues/11428)
* Account settings - Problem updating avatar [#11538](https://github.com/gravitee-io/issues/issues/11538)

**Other**

* MCP Proxy built-in {{/.well-known/oauth-protected-resource}} handling breaks backward compatibility with externally deployed APIs at the same path [#11450](https://github.com/gravitee-io/issues/issues/11450)
* EL not supported for Kafka producer topics [#11482](https://github.com/gravitee-io/issues/issues/11482)
* NGINX error on response when using Assing Content on Request [#11483](https://github.com/gravitee-io/issues/issues/11483)
* Gateway Cannot Write to /models Directory in Debian Image [#11492](https://github.com/gravitee-io/issues/issues/11492)
* APIM 4.11  – Developer Portal – Documentation Display Issue [#11496](https://github.com/gravitee-io/issues/issues/11496)
* Equals operator should not be able to be saved with a wildcard path in flow configuration [#11512](https://github.com/gravitee-io/issues/issues/11512)
* Subscription metadata silently ignored on POST /management/v2/environments/{envId}/apis/{apiId}/subscriptions [#11513](https://github.com/gravitee-io/issues/issues/11513)
* Subscription metadata not synced to gateway in live requires restart to take effect [#11517](https://github.com/gravitee-io/issues/issues/11517)
* Do not cache empty or errored EL resolution of ACL resource patterns [#11528](https://github.com/gravitee-io/issues/issues/11528)
* A single log entry with a malformed @timestamp breaks the entire logs page (HTTP 500) [#11529](https://github.com/gravitee-io/issues/issues/11529)
* Transform Headers policy addHeaders not propagated to upstream provider call on LLM Proxy APIs [#11531](https://github.com/gravitee-io/issues/issues/11531)
* V2 API duplication with plans fails: plan not copied, "Api \[<environmentId>] cannot be found" [#11535](https://github.com/gravitee-io/issues/issues/11535)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Classify gateway to backend connection failures into specific error keys [#11554](https://github.com/gravitee-io/issues/issues/11554)

**Console**

* Events are not filtered in Global Analytics graphs [#11520](https://github.com/gravitee-io/issues/issues/11520)

**Other**

* API export silently returns empty file when serialization fails [#11320](https://github.com/gravitee-io/issues/issues/11320)
* AVRO→JSON: decode Kafka record key on subscribe phase [#11507](https://github.com/gravitee-io/issues/issues/11507)

</details>


 
## Gravitee API Management 4.11.10 - June 8, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* BUG: LLM_PROXY, Bedrock streaming [#11426](https://github.com/gravitee-io/issues/issues/11426)
* \[Kafka Topic Mapping policy] OffsetFetch fails with UNKNOWN_SERVER_ERROR when client requests offsets for all topics of a group [#11495](https://github.com/gravitee-io/issues/issues/11495)

**Management API**

* MCP Tool Generation – Nullable field handling in generated inputSchema (OpenAPI import) [#11340](https://github.com/gravitee-io/issues/issues/11340)
* API rollback of undeployed changes leaves API in "out of sync" state [#11459](https://github.com/gravitee-io/issues/issues/11459)
* V4 _import/crd create path ignores flowExecution and persists defaults (mode=default, matchRequired=false) [#11476](https://github.com/gravitee-io/issues/issues/11476)
* encodage UTF-8 [#11480](https://github.com/gravitee-io/issues/issues/11480)
* JDBC: gateway warmup ApiKey appender Seq-scans key_subscriptions (missing subscription_id index) [#11494](https://github.com/gravitee-io/issues/issues/11494)
* Group error when updating V2 API settings after upgrade to 4.11.9, 4.10.16, 4.9.21 or 4.8.28 [#11510](https://github.com/gravitee-io/issues/issues/11510)

**Console**

* SharedPolicyGroup for API Message are undeployable [#11182](https://github.com/gravitee-io/issues/issues/11182)
* Platform alert API filter dropdown fails to load any APIs (v2 or v4) in v4.8.8 [#11466](https://github.com/gravitee-io/issues/issues/11466)
* Documentation - Swagger viewing issue  [#11485](https://github.com/gravitee-io/issues/issues/11485)
* Observability & Analytics Sidebar Navigation Broken in APIM 4.11.x [#11505](https://github.com/gravitee-io/issues/issues/11505)

**Portal**

* Query params for Try it out does not work [#11481](https://github.com/gravitee-io/issues/issues/11481)

**Other**

* Allow default role mapping through API V2 group endpoint [#11300](https://github.com/gravitee-io/issues/issues/11300)
* Token type validation disabled still rejects tokens with typ: JWS due to restrictive Nimbus default verifier [#11380](https://github.com/gravitee-io/issues/issues/11380)
* SSO Icon icons/thirdparty.svg not displaying in dev portal -> login [#11418](https://github.com/gravitee-io/issues/issues/11418)

</details>

<details>

<summary>Improvements</summary>

**Other**

* HTTP Callout Policy "Request body" needs to support multi-line UI. [#11504](https://github.com/gravitee-io/issues/issues/11504)

</details>


 
## Gravitee API Management 4.11.9 - June 1, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway primary stays unhealthy after restart when distributed sync is enabled [#11468](https://github.com/gravitee-io/issues/issues/11468)
* Gateway sync can hang indefinitely on slow bridge responses (no per-request timeout) [#11469](https://github.com/gravitee-io/issues/issues/11469)

**Management API**

* MAPI v2 doesn't accept group names [#11351](https://github.com/gravitee-io/issues/issues/11351)
* Audit retention cleaner fails with SocketTimeoutException on populated `audits` collections [#11434](https://github.com/gravitee-io/issues/issues/11434)

**Console**

* Audit Log event type filter in the APIM Console does not populate v4 APIs [#11429](https://github.com/gravitee-io/issues/issues/11429)
* API v2 Logging configuration - Problem when using a combination of criteria in the EL expression  [#11472](https://github.com/gravitee-io/issues/issues/11472)

**Other**

* Setting Redoc viewer as default does not apply for v4 API documents [#11188](https://github.com/gravitee-io/issues/issues/11188)
* Prometheus label http_route / http_path not appearing on proxy traffic metrics [#11335](https://github.com/gravitee-io/issues/issues/11335)
* Viewing MD documentation in the developer portal [#11366](https://github.com/gravitee-io/issues/issues/11366)
* Groups settings are not accessible, requires read permissions on organisation settings [#11388](https://github.com/gravitee-io/issues/issues/11388)
* Incorrect Response Status and Missing Error Details in Azure Service Bus Logs [#11392](https://github.com/gravitee-io/issues/issues/11392)
* Promoting APIs that exist in the target env causes subscription errors [#11398](https://github.com/gravitee-io/issues/issues/11398)
* Webhook notification configuration error [#11408](https://github.com/gravitee-io/issues/issues/11408)
* Advanced configuration is not accessible for push plan subscriptions [#11414](https://github.com/gravitee-io/issues/issues/11414)
* Regression Dynamic Routing policy with retry policy [#11444](https://github.com/gravitee-io/issues/issues/11444)
* Can't change group permission on api [#11449](https://github.com/gravitee-io/issues/issues/11449)
* Scrolling issue in the API Management UI [#11465](https://github.com/gravitee-io/issues/issues/11465)
* deadlocked on lock resources with another process errors [#11475](https://github.com/gravitee-io/issues/issues/11475)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Optimize gateway-sync SubscriptionFetcher: env-prefix index and cursor pagination [#11432](https://github.com/gravitee-io/issues/issues/11432)
* Optimize gateway-sync ApiKeyFetcher + ApiKeyAppender: cursor pagination (mirror of APIM-14087) [#11474](https://github.com/gravitee-io/issues/issues/11474)

**Management API**

* Optimize subscription expiration schedulers: ESR-correct index and remove redundant default sort [#11431](https://github.com/gravitee-io/issues/issues/11431)
* Optimize APIs search: collapse `$or \[definitionVersion IN, isNull]` and add ESR-ordered compound index [#11433](https://github.com/gravitee-io/issues/issues/11433)
* Add compound index for subscription search by plan list [#11436](https://github.com/gravitee-io/issues/issues/11436)
* Add compound index on `apis` collection for catalog category filtering [#11437](https://github.com/gravitee-io/issues/issues/11437)
* Cap `count()` cost on paginated Mongo repository searches with `maxTimeMS` [#11438](https://github.com/gravitee-io/issues/issues/11438)
* Optimize ApiKey pre-expiration scheduler fan-out (mirror of APIM-14086) [#11456](https://github.com/gravitee-io/issues/issues/11456)

**Console**

* DCR configuration UI: clarify {#client_id} placeholder and fix example renew secret endpoint [#11430](https://github.com/gravitee-io/issues/issues/11430)
* Cap `count()` cost on paginated Mongo repository searches with `maxTimeMS` [#11438](https://github.com/gravitee-io/issues/issues/11438)

**New indexes**
* Added the following indexes, which you can add manually before you upgrade to 4.11.9:
```bash
db.apis.createIndex({ environmentId:1, categories:1, name:1 }, { name: "ei1c1n1" });
  db.apis.createIndex({ environmentId:1, definitionVersion:1, name:1 }, { name: "ei1dv1n1" });
  db.keys.createIndex({ environmentId:1, updatedAt:1, _id:1 }, { name: "e1ua1i1" });
  db.keys.createIndex({ revoked:1, expireAt:1 }, { name: "r1ea1" });
  db.plans.createIndex({ crossId:1 }, { name: "ci1" });
  db.subscriptions.createIndex({ environmentId:1, updatedAt:1, _id:1 }, { name: "e1ua1i1" });
  db.subscriptions.createIndex({ plan:1, _id:1 }, { name: "p1i1" });
  db.subscriptions.createIndex({ plan:1, updatedAt:1 }, { name: "p1ua1" });
  db.subscriptions.createIndex({ status:1, endingAt:1 }, { name: "s1ea1" });
  db.audits.createIndex({ environmentId:1, createdAt:1 }, { name: "e1c1" });
```
</details>


 
## Gravitee API Management 4.11.8 - June 1, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* v4 HTTP Proxy API — null pathOperator in flow HTTP selector causes 500 NPE instead of 400 [#11491](https://github.com/gravitee-io/issues/issues/11491)

</details>


 
## Gravitee API Management 4.11.7 - May 19, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Health Check endpoint doesn't execute [#11394](https://github.com/gravitee-io/issues/issues/11394)
* Gravitee API Product adoption issues [#11417](https://github.com/gravitee-io/issues/issues/11417)
* Webhook subscriptions fail with NPE [#11419](https://github.com/gravitee-io/issues/issues/11419)

**Management API**

* APIM v4.11.x Failing Changeset || Orphan plans [#11365](https://github.com/gravitee-io/issues/issues/11365)
* API Proxy deployment using Terraform provider fail [#11378](https://github.com/gravitee-io/issues/issues/11378)
* Validation of duplicated context paths does not check secondary context paths [#11409](https://github.com/gravitee-io/issues/issues/11409)
* Shared API key renewal persists new key with environmentId=null [#11439](https://github.com/gravitee-io/issues/issues/11439)
* JDBC: Liquibase changeset 1.25.2-rebuild-key-pk-other precondition is schema-blind on Postgres/MSSQL/H2 [#11440](https://github.com/gravitee-io/issues/issues/11440)

**Console**

* Unable to Change the Custom Timeframe after Error [#11154](https://github.com/gravitee-io/issues/issues/11154)
* Deprecated plans missing from Policy Studio for v4 APIs [#11399](https://github.com/gravitee-io/issues/issues/11399)
* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)

**Portal**

* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)
* Error 500 when trying to filter logs in the developer portal [#11405](https://github.com/gravitee-io/issues/issues/11405)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Maintain an in-memory API path index to avoid full-catalog scan on path collision check [#11424](https://github.com/gravitee-io/issues/issues/11424)

</details>


 
## Gravitee API Management 4.11.6 - May 7, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* OTEL: policy.trigger.executed always true for conditional policies [#11385](https://github.com/gravitee-io/issues/issues/11385)

**Management API**

* Access control references to deleted groups prevents promotions [#11334](https://github.com/gravitee-io/issues/issues/11334)
* Global policies deleted [#11390](https://github.com/gravitee-io/issues/issues/11390)
* Exposed Entrypoints bug when using sharding tags and virtual host [#11395](https://github.com/gravitee-io/issues/issues/11395)
* Unable to connect to console anymore [#11406](https://github.com/gravitee-io/issues/issues/11406)

**Other**

* Not possible to use EL for Solace Topics  [#11261](https://github.com/gravitee-io/issues/issues/11261)
* APIM - Host in healthcheck Header  does not work [#11328](https://github.com/gravitee-io/issues/issues/11328)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Support PNA on the gateway [#11252](https://github.com/gravitee-io/issues/issues/11252)

**Management API**

* JDBC: migrate emoji-bearing NVARCHAR columns from utf8mb3 to utf8mb4 on MySQL/MariaDB [#11400](https://github.com/gravitee-io/issues/issues/11400)
* JDBC repository: support MySQL deployments with sql_require_primary_key=ON [#11401](https://github.com/gravitee-io/issues/issues/11401)
* SubscriptionReferenceTypeUpgrader & PlanReferenceTypeUpgrader improvement [#11402](https://github.com/gravitee-io/issues/issues/11402)

</details>


 
## Gravitee API Management 4.11.5 - April 30, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* NullPointerException when opening the Audit Log page in the Management UI, caused by a missing DASHBOARD reference type mapping in the service layer. [#11339](https://github.com/gravitee-io/issues/issues/11339)
* Creating a subscription on an api key plan results on two api keys generation [#11347](https://github.com/gravitee-io/issues/issues/11347)
* Console sends undefined API ID for V2 API when closing plan [#11367](https://github.com/gravitee-io/issues/issues/11367)

**Console**

* API members with Member Read and Definition Update permissions can modify group access [#11259](https://github.com/gravitee-io/issues/issues/11259)
* Re: Search user api wrong result when paginated [#11311](https://github.com/gravitee-io/issues/issues/11311)
* Roles permissions are in-consistent.  [#11324](https://github.com/gravitee-io/issues/issues/11324)

**Portal**

* Default portal navigation items are created on every Cloud environment update [#11369](https://github.com/gravitee-io/issues/issues/11369)

**Other**

* Consuming Kafka tombstone messages causes NullPointerException [#11353](https://github.com/gravitee-io/issues/issues/11353)
* PromptGuardRails policy - contentChecks filter not applied to block reason, exposing unintended classifier labels in error response [#11373](https://github.com/gravitee-io/issues/issues/11373)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Some warnings displayed after upgrade to v 4.7.x [#10862](https://github.com/gravitee-io/issues/issues/10862)

**Management API**

* Some warnings displayed after upgrade to v 4.7.x [#10862](https://github.com/gravitee-io/issues/issues/10862)
* Include API metadata in the same endpoint response as the rest of the API data [#10971](https://github.com/gravitee-io/issues/issues/10971)

**Console**

* Portal navigation items: open context menu with right click [#11384](https://github.com/gravitee-io/issues/issues/11384)

**Other**

* Add opt-in URL path normalization to the Resource Filtering policy [#11337](https://github.com/gravitee-io/issues/issues/11337)

</details>


 
## Gravitee API Management 4.11.4 - April 21, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Unable to edit inline Markdown document/page for v2 APIs and portal documentation [#11348](https://github.com/gravitee-io/issues/issues/11348)

**Portal**

* Group users of an API cannot see it in the Next Gen Portal [#11360](https://github.com/gravitee-io/issues/issues/11360)
* Documentation items permissions are different from catalog permissions [#11361](https://github.com/gravitee-io/issues/issues/11361)

</details>


 
## Gravitee API Management 4.11.3 - April 21, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Users that do not have any API Products permissions receive an error on the general configuration page of v4 APIs [#11350](https://github.com/gravitee-io/issues/issues/11350)

**Console**

* Users that do not have any API Products permissions receive an error on the general configuration page of v4 APIs [#11350](https://github.com/gravitee-io/issues/issues/11350)

**Helm Charts**

* 4.11 upgrade attempt with helm failing with openshift context error  [#11359](https://github.com/gravitee-io/issues/issues/11359)

</details>


 
## Gravitee API Management 4.11.2 - April 17, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Prometheus scrapping error: scrape request times out [#11036](https://github.com/gravitee-io/issues/issues/11036)
* Data masking policy masks the whole payload [#11303](https://github.com/gravitee-io/issues/issues/11303)
* Gateway ConcurrentModificationException during request dispatch [#11312](https://github.com/gravitee-io/issues/issues/11312)
* OpenAPI Specification Validation Policy - Validation errors [#11330](https://github.com/gravitee-io/issues/issues/11330)
* Dictionaries not available in v2 API resource configuration [#11346](https://github.com/gravitee-io/issues/issues/11346)

**Management API**

* V2 API failed to migrate to v4 due to endpoint configuration [#11264](https://github.com/gravitee-io/issues/issues/11264)
* v4 API logs are inaccessible when the analytics type is none [#11297](https://github.com/gravitee-io/issues/issues/11297)

**Console**

* endpointGroups.sharedConfiguration.headers and endpointGroups.sharedConfiguration.http Cannot Be Applied Together in v4 api defintion [#11163](https://github.com/gravitee-io/issues/issues/11163)
* endpointGroups.sharedConfiguration.headers and endpointGroups.sharedConfiguration.http Cannot Be Applied Together in v4 api defintion [#11168](https://github.com/gravitee-io/issues/issues/11168)
* The filters applied in the v4 API logs are not preserved  [#11302](https://github.com/gravitee-io/issues/issues/11302)

**Other**

* Warning - Failed to evaluate duration [#11341](https://github.com/gravitee-io/issues/issues/11341)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Add Entra ID to the OAuth2 API Resources [#11345](https://github.com/gravitee-io/issues/issues/11345)

**Other**

* When returning the protected resource metadata from the OAuth2 policy, it should include the scopes [#11343](https://github.com/gravitee-io/issues/issues/11343)

**Helm chart**

* Improve JDBC driver delivery options in the Helm chart:
  * `auto` uses bundled PostgreSQL, MariaDB, and SQL Server drivers, and uses startup download for MySQL and other custom JDBC families
  * `image` allows using a dedicated customer-provided JDBC image instead of downloading the driver at startup
  * `download` keeps the explicit startup download mode
  * `preinstalled` allows using JDBC drivers already baked into custom API and Gateway runtime images, without JDBC runtime provisioning
* Validate `jdbc.driverSource` values during chart rendering and fail on unsupported values.

</details>


 
## Gravitee API Management 4.11.1 - April 4, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Revert: Unable to reset the password [#11289](https://github.com/gravitee-io/issues/issues/11289)

</details>


## Gravitee API Management 4.11.0 - April 3, 2026

<details>

<summary>Bug Fixes</summary>

**Gateway**

* SSL enforcement policy will return a 403 if if the SSL connection is terminated at the ingress level [#11234](https://github.com/gravitee-io/issues/issues/11234)
* Duplicate traceparent header [#11248](https://github.com/gravitee-io/issues/issues/11248)
* The Health Check of the API V4 is not working as expected with tenant [#11275](https://github.com/gravitee-io/issues/issues/11275)
* Secret resolution failure in SPG when combined with multiple policies [#11279](https://github.com/gravitee-io/issues/issues/11279)
* gravitee-resource-cache-redis leaks LettuceConnectionFactory on every API redeploy [#11314](https://github.com/gravitee-io/issues/issues/11314)

**Management API**

* Promotion Button in UI Yields Parsing Error [#11277](https://github.com/gravitee-io/issues/issues/11277)
* Unable to resend or retrigger expired sign-up confirmation links [#11295](https://github.com/gravitee-io/issues/issues/11295)
* Error when deleting an API with pages [#11308](https://github.com/gravitee-io/issues/issues/11308)

**Console**

* Not able search/filter logs by path [#11255](https://github.com/gravitee-io/issues/issues/11255)
* v4 API promotions are stuck in a pending state [#11281](https://github.com/gravitee-io/issues/issues/11281)
* Unable to reset the password [#11289](https://github.com/gravitee-io/issues/issues/11289)

**Other**

* JSON Web Token policy always returns fails to validate token [#11233](https://github.com/gravitee-io/issues/issues/11233)
* Changing plan order removes the plan flows [#11247](https://github.com/gravitee-io/issues/issues/11247)
* OAuth2 token acquisition failure is silently swallowed [#11250](https://github.com/gravitee-io/issues/issues/11250)
* Webhook Logs toggle not updated after save/publish [#11257](https://github.com/gravitee-io/issues/issues/11257)
* Once I migrate certain V2 APIs to V4, they disappear from the list (/apis) in the UI [#11268](https://github.com/gravitee-io/issues/issues/11268)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* MCP Proxy: serve .well-known/oauth-protected-resource at RFC 9728 compliant host-scoped URL [#11299](https://github.com/gravitee-io/issues/issues/11299)

**Management API**

* Intermittent 500 Error during API Creation: primaryOwner.notFound [#11229](https://github.com/gravitee-io/issues/issues/11229)

**Other**

* Support client\_secret\_basic authentication for OAuth2 token endpoint [#11249](https://github.com/gravitee-io/issues/issues/11249)
* Update IP Filtering policy documentation in [#11251](https://github.com/gravitee-io/issues/issues/11251)
* Add the scope field to the WWW-Authenticate header in the OAuth2 Policy [#11307](https://github.com/gravitee-io/issues/issues/11307)

</details>
