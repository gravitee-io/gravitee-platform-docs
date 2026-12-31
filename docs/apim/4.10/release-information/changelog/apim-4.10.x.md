# APIM 4.10.x
 
## Gravitee API Management 4.10.59 - December 31, 2026

 
## Gravitee API Management 4.10.58 - December 23, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.57 - December 22, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.56 - December 21, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* V2 to V4 migration leaves the API partially migrated when the dynamic properties JOLT transformation is invalid [#12195](https://github.com/gravitee-io/issues/issues/12195)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.55 - December 18, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.54 - December 18, 2026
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


 
## Gravitee API Management 4.10.53 - December 16, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.52 - December 15, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Nginx portal config difference with IPV4_ONLY (no /next) [#12080](https://github.com/gravitee-io/issues/issues/12080)

**Event Stream Management**

* Webhook entrypoint forwards the Kafka record Host header and overrides the callback URL host [#12144](https://github.com/gravitee-io/issues/issues/12144)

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


 
## Gravitee API Management 4.10.51 - December 14, 2026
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


 
## Gravitee API Management 4.10.50 - December 11, 2026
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


 
## Gravitee API Management 4.10.49 - December 10, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* SQL Server Hard Limit on Total APIs in an Environment [#12057](https://github.com/gravitee-io/issues/issues/12057)
* APIM Console / Management API fails with large API definition: Cannot read properties of null (reading 'pagination') [#12123](https://github.com/gravitee-io/issues/issues/12123)
* v2 API Logs: HTTP Status filter has no 499, and shows empty when opened from Overview with a 499 filter [#12139](https://github.com/gravitee-io/issues/issues/12139)
* Tracing: a policy without a condition reports another instance's condition and "executed" flag

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.48 - December 9, 2026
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


 
## Gravitee API Management 4.10.47 - December 8, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Automation API: an API update wipes plan hrids, and a failed update leaves them null [#12135](https://github.com/gravitee-io/issues/issues/12135)

**Other**

* Application group updates do not invalidate cached effective permissions [#11987](https://github.com/gravitee-io/issues/issues/11987)
* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)
* \[UI] Chart issue [#12071](https://github.com/gravitee-io/issues/issues/12071)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.46 - December 7, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Invalid Vault path returns 504 instead of error after deploy/restart [#12000](https://github.com/gravitee-io/issues/issues/12000)
* mTLS plan rejects client certificates forwarded by AWS ALB (+ in header decoded as space) [#12106](https://github.com/gravitee-io/issues/issues/12106)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.45 - December 4, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Async rate limit stays disabled until gateway restart when a request is dropped while waiting for the per-key lock [#12120](https://github.com/gravitee-io/issues/issues/12120)

</details>

<details>

<summary>Security</summary>

* Security improvements
</details>


 
## Gravitee API Management 4.10.44 - December 3, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Manual Refresh Needed to View "Authentication is required to view this folder" Folders After Login [#11933](https://github.com/gravitee-io/issues/issues/11933)
* Portal navigation editor accepts a whitespace-only title and loses the input on the server error [#11962](https://github.com/gravitee-io/issues/issues/11962)
* When new Developer Portal set as default, Console “Open Website” link opens a 404 page [#12039](https://github.com/gravitee-io/issues/issues/12039)

**Other**

* Hide the rollback action in API deployment history for read-only (automation-managed) APIs [#11903](https://github.com/gravitee-io/issues/issues/11903)
* notifiers.webhook.whitelist does not restrict API Notification webhooks [#11993](https://github.com/gravitee-io/issues/issues/11993)
* Subscriber is not emailed when their subscription is accepted or rejected (additional recipients are dropped in NotifierServiceImpl) [#12051](https://github.com/gravitee-io/issues/issues/12051)
* OAS Validation returns only a generic error for an OpenAPI 3.1 specification [#12053](https://github.com/gravitee-io/issues/issues/12053)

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


 
## Gravitee API Management 4.10.43 - November 30, 2026
<details>

<summary>Bug Fixes</summary>

**Event Stream Management**

*  Pods crash when JWKS is unavailable [#12076](https://github.com/gravitee-io/issues/issues/12076)

**Other**

* Emulate v4 engine: rate-limit counters shared across flows when policies use the same key [#11991](https://github.com/gravitee-io/issues/issues/11991)
* Alert template "Automatically create this alert for every new API" is not applied to v4 APIs [#12031](https://github.com/gravitee-io/issues/issues/12031)
* API alert with RATE condition missing comparison is persisted despite a 500 and breaks the API alerts list [#12056](https://github.com/gravitee-io/issues/issues/12056)
* Federated API ingest does not set environmentId on plans: plan insert fails on JDBC, and plans are saved without an environment on MongoDB [#12090](https://github.com/gravitee-io/issues/issues/12090)
* Console SSO login fails when console.authentication.expose.idToken is set to false [#12115](https://github.com/gravitee-io/issues/issues/12115)

</details>

## Gravitee API Management 4.10.42 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements
</details>

## Gravitee API Management 4.10.41 - November 29, 2026
<details>

<summary>Security</summary>

* Security improvements

</details>


 
## Gravitee API Management 4.10.40 - November 27, 2026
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

## Gravitee API Management 4.10.39 - November 26, 2026

 
## Gravitee API Management 4.10.38 - November 20, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Archiving an application doesn’t release its API keys, so their values can never be reused [#12046](https://github.com/gravitee-io/issues/issues/12046)

</details>


 
## Gravitee API Management 4.10.37 - November 19, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* Classic Portal hides the client registration provider's error when it refuses an application's registration [#12072](https://github.com/gravitee-io/issues/issues/12072)

**Other**

* GitHub fetcher imports files larger than 1 MB as empty content [#12083](https://github.com/gravitee-io/issues/issues/12083)
* API “Sharding tags” page lists tags the user is not allowed to use (Classic console and Gamma) [#12085](https://github.com/gravitee-io/issues/issues/12085)

</details>


 
## Gravitee API Management 4.10.36 - November 13, 2026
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
* OAS Validation (OAS 3.1) rejects query parameters declared via $ref as “Unexpected query parameters” [#12038](https://github.com/gravitee-io/issues/issues/12038)

</details>

<details>

<summary>Improvements</summary>

**Other**

* "Server unreachable" shown for Console log searches that succeed server-side (hardcoded 30s client timeout) [#11997](https://github.com/gravitee-io/issues/issues/11997)

</details>


 
## Gravitee API Management 4.10.35 - November 2, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* SSE event with multiline data not well formatted [#12001](https://github.com/gravitee-io/issues/issues/12001)
* API Traffic entrypoint response status and header are wrongly captured [#12002](https://github.com/gravitee-io/issues/issues/12002)

**Console**

* Custom/shared API key fields sometimes missing when creation a subscription from API [#11975](https://github.com/gravitee-io/issues/issues/11975)

**Other**

* RabbitMQ with consumer and producer works incorrect [#9861](https://github.com/gravitee-io/issues/issues/9861)
* V4→V2 rollback refused by the plan check leaves the API half-converted, and the Console API list returns 500 for the whole environment [#11931](https://github.com/gravitee-io/issues/issues/11931)
* subscription - PAUSED, RESUMED and CLOSED events do not carry the subscription id [#11973](https://github.com/gravitee-io/issues/issues/11973)
* Async rate-limit flush fails with Redis timeouts when many keys are pending [#11980](https://github.com/gravitee-io/issues/issues/11980)
* Group: Primary_owner role transfer doesn't work [#12005](https://github.com/gravitee-io/issues/issues/12005)
* Dead Letter Queue (DLQ) not working for Webhook API [#12009](https://github.com/gravitee-io/issues/issues/12009)

</details>


 
## Gravitee API Management 4.10.34 - October 23, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Duplicate items across Gravitee pagination pages [#11957](https://github.com/gravitee-io/issues/issues/11957)

**Other**

* DCR application_type case-sensitive comparison causes WEB/NATIVE/BROWSER apps to be classified as SERVICE [#11230](https://github.com/gravitee-io/issues/issues/11230)
* Double slash after migration to V4 API [#11612](https://github.com/gravitee-io/issues/issues/11612)
* Gateway that shuts down cleanly is never marked STOPPED, stays UNKNOWN forever [#11882](https://github.com/gravitee-io/issues/issues/11882)
* APIM Gateway not reloading TLS certificate after cert-manager rotation [#11910](https://github.com/gravitee-io/issues/issues/11910)
* Console requires a client secret for an OIDC identity provider that the Management API accepts without one [#11911](https://github.com/gravitee-io/issues/issues/11911)

</details>


 
## Gravitee API Management 4.10.33 - October 14, 2026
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


 
## Gravitee API Management 4.10.32 - October 5, 2026
<details>

<summary>Bug Fixes</summary>

**Portal**

* New Developer Portal: "Sign up" link still displayed when "Allow User Registration" is disabled [#11793](https://github.com/gravitee-io/issues/issues/11793)
* Card Grid Never Adapts to Narrow Windows [#11863](https://github.com/gravitee-io/issues/issues/11863)

**Other**

* APIM 4.9.0 Upgrade Fails: unknown setting \[index.lifecycle.name] During Elasticsearch Template Creation [#10912](https://github.com/gravitee-io/issues/issues/10912)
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


 
## Gravitee API Management 4.10.31 - September 21, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Add the path in the Traffic API (API V4) [#10815](https://github.com/gravitee-io/issues/issues/10815)

**Other**

* Issue with Syncing between Replica when Distributed Sync is Enabled [#11742](https://github.com/gravitee-io/issues/issues/11742)
* JsonPath error java.lang.NoClassDefFoundError: Could not initialize class io.gravitee.el.spel.function.json.JsonPathFunction [#11765](https://github.com/gravitee-io/issues/issues/11765)
* API promotion still fails with DuplicateKeyException on apim_promotions after concurrent write conflict fix [#11775](https://github.com/gravitee-io/issues/issues/11775)
* Debug mode permanently skips an API on a Gateway after one incomplete debug [#11780](https://github.com/gravitee-io/issues/issues/11780)
* HTTP/2 large request uploads significantly slower than HTTP/1.1 through Gravitee Gateway [#11789](https://github.com/gravitee-io/issues/issues/11789)
* Data Logging Masking Policy – Header Masking Not Applied in Response Phase [#11791](https://github.com/gravitee-io/issues/issues/11791)
* Data Logging Masking Policy – Regex Causes Over-masking [#11792](https://github.com/gravitee-io/issues/issues/11792)
* Per-API Health Check Alert Option Missing From Console UI [#11807](https://github.com/gravitee-io/issues/issues/11807)

</details>


 
## Gravitee API Management 4.10.30 - September 7, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Promoting APIs that exist in the target env causes subscription errors [#11398](https://github.com/gravitee-io/issues/issues/11398)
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

</details>


 
## Gravitee API Management 4.10.29 - August 31, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Organization-level Identity Provider (IdP) "Disable" toggle only hides UI element, remains active in backend [#11717](https://github.com/gravitee-io/issues/issues/11717)

**Other**

* Kafka Gateway - ACL & Topic mapping causing TOPIC_AUTHORIZATION_FAILED [#11177](https://github.com/gravitee-io/issues/issues/11177)
* Promotion on v4: Response template Status code set to 0 [#11605](https://github.com/gravitee-io/issues/issues/11605)
* ClearTextUpgrade still defaults to true on new HTTP/1.1 endpoints [#11741](https://github.com/gravitee-io/issues/issues/11741)
* Webhook entrypoint: OAuth2 token request is sent using the absolute-form request line, and is rejected by intermediate proxies [#11745](https://github.com/gravitee-io/issues/issues/11745)
* Portal Next — login page not centered in Firefox [#11748](https://github.com/gravitee-io/issues/issues/11748)
* Time-series analytics return buckets outside the requested window, shifting every point by one interval

</details>


 
## Gravitee API Management 4.10.28 - August 21, 2026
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
* API promotion fails with DuplicateKeyException on apim_promotions [#11591](https://github.com/gravitee-io/issues/issues/11591)
* High cardinality of APM data due to transaction.name including concrete path values and query params [#11673](https://github.com/gravitee-io/issues/issues/11673)
* Two dictionaries can share one runtime slot; removing either breaks the other until restart [#11674](https://github.com/gravitee-io/issues/issues/11674)
* Multiple applications can be created with the same client id [#11692](https://github.com/gravitee-io/issues/issues/11692)
* kafka-acl 3.0.2 causes gateway OOM: ACL matching structure rebuilt per Kafka connection instead of shared [#11706](https://github.com/gravitee-io/issues/issues/11706)
* Nil pointer panic in subscription webhook when Application/API has no context defined [#11722](https://github.com/gravitee-io/issues/issues/11722)
* Metadata block export after v4 migration [#11726](https://github.com/gravitee-io/issues/issues/11726)

</details>

<details>

<summary>Improvements</summary>

**Console**

* leave XSLT parameters unbound when their expression resolves to no value [#11738](https://github.com/gravitee-io/issues/issues/11738)
* API Runtime Logs: default Period to Last 5 Minutes instead of None [#11739](https://github.com/gravitee-io/issues/issues/11739)

**Other**

* \[APIM] Creating a service account without `lastname` via mAPI fails        with 500 instead of 400 [#11685](https://github.com/gravitee-io/issues/issues/11685)

</details>


 
## Gravitee API Management 4.10.27 - August 7, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* MAPI v1 ApiConverter Incorrectly Deserializes V4 API Definitions, Causing Repeated Errors in Management API Logs [#11586](https://github.com/gravitee-io/issues/issues/11586)

**Console**

* Unable to update membership groups across multiple environments after upgrade [#11656](https://github.com/gravitee-io/issues/issues/11656)

**Portal**

* Role permission are overlapping with environment [#11404](https://github.com/gravitee-io/issues/issues/11404)

**Other**

* Endpoint Health Check Dashboard raises an error in case of disabled ElasticSearch DB [#11530](https://github.com/gravitee-io/issues/issues/11530)
* Webhook OAuth2 "Client Secret (Basic)" auth incorrectly URL-encodes Client ID/Secret before Base64, breaking credentials containing special characters [#11570](https://github.com/gravitee-io/issues/issues/11570)
* clearTextUpgrade Defaults to true with HTTP_1_1 on Newly Added Endpoints [#11598](https://github.com/gravitee-io/issues/issues/11598)
* PostgreSQL deadlock in JdbcCommandRepository.delete() during search indexer command cleanup [#11644](https://github.com/gravitee-io/issues/issues/11644)
* Impossible to filter by deprecated plan into subscriptions list [#11663](https://github.com/gravitee-io/issues/issues/11663)
* OAS Validation policy falsely rejects valid string parameters when schema uses top-level oneOf/anyOf without type (OAS 3.0 / Atlassian SRV path) [#11675](https://github.com/gravitee-io/issues/issues/11675)
* Console: Dictionary property edit dialog enforces 160-character limit (create has no limit) [#11680](https://github.com/gravitee-io/issues/issues/11680)

</details>


 
## Gravitee API Management 4.10.26 - July 28, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)
* API Key plan with empty custom API key header does not keep the empty value after editing the plan [#11603](https://github.com/gravitee-io/issues/issues/11603)

**Portal**

* Portal analytics/logs date filter unusable when browser language is not English [#11626](https://github.com/gravitee-io/issues/issues/11626)

**Other**

* Redis resources cannot be disabled [#11407](https://github.com/gravitee-io/issues/issues/11407)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

**Portal**

* Trim leading and trailing whitespace from the client_id field in the UI [#11655](https://github.com/gravitee-io/issues/issues/11655)

</details>


 
## Gravitee API Management 4.10.25 - July 21, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* API list no longer shows when an API is out of sync [#11610](https://github.com/gravitee-io/issues/issues/11610)

**Other**

* Latency issue using redis rate-limit. [#11546](https://github.com/gravitee-io/issues/issues/11546)
* \[gravitee-policy-aws-lambda] 3.4.0 Upgrade Causing Blocked Thread Warnings and Potential Gateway Performance Impact [#11552](https://github.com/gravitee-io/issues/issues/11552)
* Overview dashboard does not respect role permissions [#11555](https://github.com/gravitee-io/issues/issues/11555)
* Portal exposes other user's subscription details to users without applications [#11584](https://github.com/gravitee-io/issues/issues/11584)
* Policy "Interrupt" in response flow [#11623](https://github.com/gravitee-io/issues/issues/11623)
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


 
## Gravitee API Management 4.10.24 - July 11, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* SSE Messages Received Out of Order [#11587](https://github.com/gravitee-io/issues/issues/11587)
* Groovy error after upgrading from APIM 4.9.26 to 4.9.27 [#11625](https://github.com/gravitee-io/issues/issues/11625)

</details>


 
## Gravitee API Management 4.10.23 - July 9, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Rate limit silently bypassed on 4.11.16 (Redis: Connection is closed) [#11621](https://github.com/gravitee-io/issues/issues/11621)

**Console**

* Groovy policy configuration form shows the wrong fields in the console [#11617](https://github.com/gravitee-io/issues/issues/11617)

</details>


 
## Gravitee API Management 4.10.22 - July 3, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Client abort does not release the http-proxy endpoint connection pool slot (v4 API) [#11596](https://github.com/gravitee-io/issues/issues/11596)

**Management API**

* DELETE API returns 500 instead of 404 when API doesn't exist - causes GKO reconcile loop [#11597](https://github.com/gravitee-io/issues/issues/11597)

</details>


 
## Gravitee API Management 4.10.21 - July 1, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway requestTimeout ignored in helm charts [#11500](https://github.com/gravitee-io/issues/issues/11500)
* #request.xmlContent on malformed XML blocks the Vert.x event loop (sanitizeContent infinite loop) [#11522](https://github.com/gravitee-io/issues/issues/11522)

**Console**

* Impossible to set a group admin [#11544](https://github.com/gravitee-io/issues/issues/11544)
* User details - Groups roles name are truncated [#11545](https://github.com/gravitee-io/issues/issues/11545)

**Other**

* Long version number breaks the layout in the Developer Portal [#11364](https://github.com/gravitee-io/issues/issues/11364)
* Traffic shadowing does not work with failover for v2 APIs [#11477](https://github.com/gravitee-io/issues/issues/11477)

</details>


 
## Gravitee API Management 4.10.20 - June 25, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Gateway with LLM proxy API deployed won't start  [#11574](https://github.com/gravitee-io/issues/issues/11574)

</details>


 
## Gravitee API Management 4.10.19 - June 24, 2026

{% hint style="warning" %}
There is a known issue with LLM Proxy APIs in this version of APIM. If you have at least an LLM Proxy API deployed to your Gateway, do not upgrade to this version of APIM. Upgrade to version 4.10.20+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Console**

* Debug mode selects SaaS gateway instead of hybrid gateway when API has a sharding tag [#11533](https://github.com/gravitee-io/issues/issues/11533)

**Other**

* Dynamic Routing redirect rules broken  [#11571](https://github.com/gravitee-io/issues/issues/11571)

</details>


 
## Gravitee API Management 4.10.18 - June 20, 2026

{% hint style="warning" %}
There is a known issue with the flows in this version of APIM. Do not upgrade to this version of APIM. Upgrade to version 4.10.20+.
{% endhint %}

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Produce OpenTelemetry server spans [#11046](https://github.com/gravitee-io/issues/issues/11046)
* Disable external entities on the EL xmlContent XMLInputFactory (XXE hardening) [#11527](https://github.com/gravitee-io/issues/issues/11527)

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
* Do not cache empty or errored EL resolution of ACL resource patterns [#11528](https://github.com/gravitee-io/issues/issues/11528)
* A single log entry with a malformed @timestamp breaks the entire logs page (HTTP 500) [#11529](https://github.com/gravitee-io/issues/issues/11529)

</details>

<details>

<summary>Improvements</summary>

**Console**

* Events are not filtered in Global Analytics graphs [#11520](https://github.com/gravitee-io/issues/issues/11520)

**Other**

* API export silently returns empty file when serialization fails [#11320](https://github.com/gravitee-io/issues/issues/11320)
* AVRO→JSON: decode Kafka record key on subscribe phase [#11507](https://github.com/gravitee-io/issues/issues/11507)

</details>


 
## Gravitee API Management 4.10.17 - June 8, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[Kafka Topic Mapping policy] OffsetFetch fails with UNKNOWN_SERVER_ERROR when client requests offsets for all topics of a group [#11495](https://github.com/gravitee-io/issues/issues/11495)

**Management API**

* MCP Tool Generation – Nullable field handling in generated inputSchema (OpenAPI import) [#11340](https://github.com/gravitee-io/issues/issues/11340)
* API rollback of undeployed changes leaves API in "out of sync" state [#11459](https://github.com/gravitee-io/issues/issues/11459)
* V4 _import/crd create path ignores flowExecution and persists defaults (mode=default, matchRequired=false) [#11476](https://github.com/gravitee-io/issues/issues/11476)
* encodage UTF-8 [#11480](https://github.com/gravitee-io/issues/issues/11480)
* v4 HTTP Proxy API — null pathOperator in flow HTTP selector causes 500 NPE instead of 400 [#11491](https://github.com/gravitee-io/issues/issues/11491)
* Group error when updating V2 API settings after upgrade to 4.11.9, 4.10.16, 4.9.21 or 4.8.28 [#11510](https://github.com/gravitee-io/issues/issues/11510)

**Console**

* Platform alert API filter dropdown fails to load any APIs (v2 or v4) in v4.8.8 [#11466](https://github.com/gravitee-io/issues/issues/11466)
* Documentation - Swagger viewing issue  [#11485](https://github.com/gravitee-io/issues/issues/11485)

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


 
## Gravitee API Management 4.10.16 - June 1, 2026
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
* Danish characters in category names are altered or not displayed correctly in Dev Portal [#11321](https://github.com/gravitee-io/issues/issues/11321)
* Prometheus label http_route / http_path not appearing on proxy traffic metrics [#11335](https://github.com/gravitee-io/issues/issues/11335)
* Viewing MD documentation in the Developer Portal [#11366](https://github.com/gravitee-io/issues/issues/11366)
* Webhook notification configuration error [#11408](https://github.com/gravitee-io/issues/issues/11408)
* Regression Dynamic Routing policy with retry policy [#11444](https://github.com/gravitee-io/issues/issues/11444)
* Can't change group permission on API [#11449](https://github.com/gravitee-io/issues/issues/11449)
* Scrolling issue in the API Management UI [#11465](https://github.com/gravitee-io/issues/issues/11465)
* deadlocked on lock resources with another process errors [#11475](https://github.com/gravitee-io/issues/issues/11475)

</details>

<details>

<summary>Improvements</summary>

**Console**

* DCR configuration UI: clarify {#client_id} placeholder and fix example renew secret endpoint [#11430](https://github.com/gravitee-io/issues/issues/11430)

</details>


 
## Gravitee API Management 4.10.15 - May 19, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Health Check endpoint doesn't execute [#11394](https://github.com/gravitee-io/issues/issues/11394)

**Management API**

* Validation of duplicated context paths does not check secondary context paths [#11409](https://github.com/gravitee-io/issues/issues/11409)
* Shared API key renewal persists new key with environmentId=null [#11439](https://github.com/gravitee-io/issues/issues/11439)

**Console**

* Unable to Change the Custom Timeframe after Error [#11154](https://github.com/gravitee-io/issues/issues/11154)
* Deprecated plans missing from Policy Studio for v4 APIs [#11399](https://github.com/gravitee-io/issues/issues/11399)
* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)

**Portal**

* Payload Search Not Working [#11403](https://github.com/gravitee-io/issues/issues/11403)
* Error 500 when trying to filter logs in the developer portal [#11405](https://github.com/gravitee-io/issues/issues/11405)

</details>


 
## Gravitee API Management 4.10.14 - May 7, 2026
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

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Support PNA on the gateway [#11252](https://github.com/gravitee-io/issues/issues/11252)

</details>


 
## Gravitee API Management 4.10.13 - April 30, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Creating a subscription on an api key plan results on two api keys generation [#11347](https://github.com/gravitee-io/issues/issues/11347)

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

**Other**

* Add opt-in URL path normalization to the Resource Filtering policy [#11337](https://github.com/gravitee-io/issues/issues/11337)

</details>


 
## Gravitee API Management 4.10.12 - April 17, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Prometheus scrapping error: scrape request times out [#11036](https://github.com/gravitee-io/issues/issues/11036)
* Dynamic routing policies are unable to correctly render the endpoint for certain routing rules. [#11272](https://github.com/gravitee-io/issues/issues/11272)
* Dynamic Routing policy using only default endpoint with retry policy [#11280](https://github.com/gravitee-io/issues/issues/11280)
* Groovy policy at ORG level throws exception when modifying response status code [#11293](https://github.com/gravitee-io/issues/issues/11293)
* Data masking policy masks the whole payload [#11303](https://github.com/gravitee-io/issues/issues/11303)
* gravitee-resource-cache-redis leaks LettuceConnectionFactory on every API redeploy [#11314](https://github.com/gravitee-io/issues/issues/11314)
* OpenAPI Specification Validation Policy - Validation errors [#11330](https://github.com/gravitee-io/issues/issues/11330)
* Dictionaries not available in v2 API resource configuration [#11346](https://github.com/gravitee-io/issues/issues/11346)

**Management API**

* V2 API failed to migrate to v4 due to endpoint configuration [#11264](https://github.com/gravitee-io/issues/issues/11264)
* v4 API logs are inaccessible when the analytics type is none [#11297](https://github.com/gravitee-io/issues/issues/11297)
* API logs are not displayed when multiple status filters are used [#11305](https://github.com/gravitee-io/issues/issues/11305)

**Console**

* endpointGroups.sharedConfiguration.headers and endpointGroups.sharedConfiguration.http Cannot Be Applied Together in v4 api defintion [#11163](https://github.com/gravitee-io/issues/issues/11163)
* endpointGroups.sharedConfiguration.headers and endpointGroups.sharedConfiguration.http Cannot Be Applied Together in v4 api defintion [#11168](https://github.com/gravitee-io/issues/issues/11168)
* The filters applied in the v4 API logs are not preserved  [#11302](https://github.com/gravitee-io/issues/issues/11302)

**Other**

* Warning - Failed to evaluate duration [#11341](https://github.com/gravitee-io/issues/issues/11341)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* MCP Proxy: serve .well-known/oauth-protected-resource at RFC 9728 compliant host-scoped URL [#11299](https://github.com/gravitee-io/issues/issues/11299)

**Console**

* Add Entra ID to the OAuth2 API Resources [#11345](https://github.com/gravitee-io/issues/issues/11345)

**Other**

* Add the scope field to the WWW-Authenticate header in the OAuth2 Policy [#11307](https://github.com/gravitee-io/issues/issues/11307)

</details>


 
## Gravitee API Management 4.10.11 - April 3, 2026
<details>

<summary>Bug Fixes</summary>

**Console**

* Revert: Unable to reset the password [#11289](https://github.com/gravitee-io/issues/issues/11289)

</details>

 
## Gravitee API Management 4.10.10 - April 2, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* No error message for V2 API without V4 emulation in 4.9.x [#11126](https://github.com/gravitee-io/issues/issues/11126)

**Management API**

* Unable to import path mapping from swagger document [#10806](https://github.com/gravitee-io/issues/issues/10806)
* No error message for V2 API without V4 emulation in 4.9.x [#11126](https://github.com/gravitee-io/issues/issues/11126)
* Unable to resend or retrigger expired sign-up confirmation links [#11295](https://github.com/gravitee-io/issues/issues/11295)
* Error when deleting an API with pages [#11308](https://github.com/gravitee-io/issues/issues/11308)

**Console**

* No error message for V2 API without V4 emulation in 4.9.x [#11126](https://github.com/gravitee-io/issues/issues/11126)
* Unable to reset the password [#11289](https://github.com/gravitee-io/issues/issues/11289)

</details>

<details>

<summary>Improvements</summary>

**Other**

* PostgreSQL character limit of 256 for flows [#11087](https://github.com/gravitee-io/issues/issues/11087)
* Update IP Filtering policy documentation in  [#11251](https://github.com/gravitee-io/issues/issues/11251)

</details>


 
## Gravitee API Management 4.10.9 - March 27, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* SSL enforcement policy will return a 403 if if the SSL connection is terminated at the ingress level [#11234](https://github.com/gravitee-io/issues/issues/11234)
* Dynamic dictionary not deployed when environment is not the default one [#11236](https://github.com/gravitee-io/issues/issues/11236)
* JWT plans can only have one subscription transfer [#11246](https://github.com/gravitee-io/issues/issues/11246)
* Duplicate traceparent header [#11248](https://github.com/gravitee-io/issues/issues/11248)
* The Health Check of the API V4 is not working as expected with tenant [#11275](https://github.com/gravitee-io/issues/issues/11275)
* Secret resolution failure in SPG when combined with multiple policies [#11279](https://github.com/gravitee-io/issues/issues/11279)

**Management API**

* Promotion Button in UI Yields Parsing Error [#11277](https://github.com/gravitee-io/issues/issues/11277)

**Console**

* Missing fields when creating an alert [#10802](https://github.com/gravitee-io/issues/issues/10802)
* Locations in Admin Console time out due to requests being sent to old Groups API Endpoint where pagination is not implemented [#10843](https://github.com/gravitee-io/issues/issues/10843)
* \[Logging] API Level logs missing details if one of the checkbox is unchecked [#11116](https://github.com/gravitee-io/issues/issues/11116)
* Error when importing an API from OpenAPI Spec & "Add OpenAPI Specification Validation" enabled [#11128](https://github.com/gravitee-io/issues/issues/11128)
* Not able search/filter logs by path [#11255](https://github.com/gravitee-io/issues/issues/11255)
* v4 API promotions are stuck in a pending state [#11281](https://github.com/gravitee-io/issues/issues/11281)

**Portal**

* Portal-Next: MCP functionalities no longer shown [#11187](https://github.com/gravitee-io/issues/issues/11187)

**Other**

* Bootstrap URL for Kafka DLQ endpoint does not support Expression Language [#10906](https://github.com/gravitee-io/issues/issues/10906)
* Application menu not showing up on first login [#10951](https://github.com/gravitee-io/issues/issues/10951)
* Promotion request is not found in Audit of the target environment. [#11065](https://github.com/gravitee-io/issues/issues/11065)
* json-validation policy error key [#11152](https://github.com/gravitee-io/issues/issues/11152)
* Agent Mesh - Generate Tools from OpenAPI [#11165](https://github.com/gravitee-io/issues/issues/11165)
* \[V4 Emulation] IllegalStateException: HTTP/2 streams failing due to missing Content-Length validation [#11191](https://github.com/gravitee-io/issues/issues/11191)
* FreeMarker template error in v4-message-log.ftl when Kafka metadata contains byte\[] [#11220](https://github.com/gravitee-io/issues/issues/11220)
* OpenAPI Specification Validation Policy - Validation errors [#11223](https://github.com/gravitee-io/issues/issues/11223)
* MCP Tool Generation: Operation descriptions and business rules are missing from generated tools [#11226](https://github.com/gravitee-io/issues/issues/11226)
* Detaching an API looses API context after confirmation [#11239](https://github.com/gravitee-io/issues/issues/11239)
* Kafka gateways is throwing recurrent "Thread blocked" errors [#11242](https://github.com/gravitee-io/issues/issues/11242)
* Changing plan order removes the plan flows [#11247](https://github.com/gravitee-io/issues/issues/11247)
* OAuth2 token acquisition failure is silently swallowed [#11250](https://github.com/gravitee-io/issues/issues/11250)
* Webhook Logs toggle not updated after save/publish [#11257](https://github.com/gravitee-io/issues/issues/11257)
* Once I migrate certain V2 APIs to V4, they disappear from the list (/apis) in the UI [#11268](https://github.com/gravitee-io/issues/issues/11268)
* Migration to v4 engine : flows on deprecated plans not visible anymore [#11269](https://github.com/gravitee-io/issues/issues/11269)

</details>

<details>

<summary>Improvements</summary>

**Other**

* Api Categories exported by IDs instead of names [#10944](https://github.com/gravitee-io/issues/issues/10944)
* Allow for larger values in APIM Dictionary properties [#11047](https://github.com/gravitee-io/issues/issues/11047)
* \[gravitee-policy-aws-lambda] Unexpected Retry and Duplicate Invocation of AWS Lambda via Gravitee API Gateway [#11096](https://github.com/gravitee-io/issues/issues/11096)
* "Thread blocked" error received when invalid creadentials set for Elastic Search [#11184](https://github.com/gravitee-io/issues/issues/11184)
* Support client_secret_basic authentication for OAuth2 token endpoint [#11249](https://github.com/gravitee-io/issues/issues/11249)

</details>


 
## Gravitee API Management 4.10.8 - March 12, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Not able to reference kubernetes secret in Sharedpolicy group resource and then use it in api for use case such as Oauth server authentication [#11041](https://github.com/gravitee-io/issues/issues/11041)
* Missing node_health prometheus metric with 4.9.11 [#11095](https://github.com/gravitee-io/issues/issues/11095)
* Keystore watch stop working after KeyStore failed to load [#11121](https://github.com/gravitee-io/issues/issues/11121)

**Management API**

* User Attributes Not Resolved in Mail Templates [#11207](https://github.com/gravitee-io/issues/issues/11207)

**Console**

* Entrypoints mapping display bug. [#11053](https://github.com/gravitee-io/issues/issues/11053)
* For large number of requests Min Response Time says: No data to display [#11086](https://github.com/gravitee-io/issues/issues/11086)
* Dynamic property - Fix the help message under cron expression [#11140](https://github.com/gravitee-io/issues/issues/11140)
* Broken 'Open log settings' link in V4 Protocol Mediation API log details [#11167](https://github.com/gravitee-io/issues/issues/11167)
* Dynamic properties not getting saved in 4.10.X [#11175](https://github.com/gravitee-io/issues/issues/11175)
* Custom statistics on the User-Agent [#11203](https://github.com/gravitee-io/issues/issues/11203)

**Portal**

* Button "back to category" disappears in dev portal [#11204](https://github.com/gravitee-io/issues/issues/11204)
* Ui bug in developer portal [#11214](https://github.com/gravitee-io/issues/issues/11214)

**Other**

* Kafka OAUTHBEARER reconnection not triggered by the Kafka Client with JWT Plan [#10491](https://github.com/gravitee-io/issues/issues/10491)
* 404 (Not Found) requests not visible in Console Analytics despite correct configuration [#11014](https://github.com/gravitee-io/issues/issues/11014)
* Azure OpenAI model name mismatch prevents LLM cost metrics from being sent [#11227](https://github.com/gravitee-io/issues/issues/11227)
* JSON Web Token policy always returns fails to validate token [#11233](https://github.com/gravitee-io/issues/issues/11233)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* Intermittent 500 Error during API Creation: primaryOwner.notFound [#11229](https://github.com/gravitee-io/issues/issues/11229)

**Other**

* Support EL secret for authentication in LLM Proxy endpoints [#11198](https://github.com/gravitee-io/issues/issues/11198)

</details>


 
## Gravitee API Management 4.10.7 - February 27, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Failover retries leak endpoint query parameters across attempts in HTTP proxy connector [#11164](https://github.com/gravitee-io/issues/issues/11164)
* Gateway cannot auto-recover if Elasticsearch goes down and then comes back online [#11176](https://github.com/gravitee-io/issues/issues/11176)
* Cannot override cloud client http version [#11186](https://github.com/gravitee-io/issues/issues/11186)
* ECS Logging format support [#11189](https://github.com/gravitee-io/issues/issues/11189)

**Management API**

* The mAPI is unreachable when a connection cannot be made to Cloud [#10307](https://github.com/gravitee-io/issues/issues/10307)
* V4 Migration: 400 Error on endpoint updates when 'System Proxy' is enabled in V2 [#11113](https://github.com/gravitee-io/issues/issues/11113)
* Cannot override cloud client http version [#11186](https://github.com/gravitee-io/issues/issues/11186)

**Console**

* \[UI Bug] LDAP Resource "User search base" field auto-populates with default value on edit [#11072](https://github.com/gravitee-io/issues/issues/11072)

**Portal**

* Portal-Next: AsyncAPI rendering not working [#11119](https://github.com/gravitee-io/issues/issues/11119)
* API Catalog API Visibility [#11155](https://github.com/gravitee-io/issues/issues/11155)

**Other**

* Promotion requests accepted from the main dashboard are not auto refreshed [#11062](https://github.com/gravitee-io/issues/issues/11062)
* APIs that do not pass the security chain are not shown in the new v4 analytics dashboard [#11131](https://github.com/gravitee-io/issues/issues/11131)
* Lack of resources configuration validation and sanitization for Native APIs [#11161](https://github.com/gravitee-io/issues/issues/11161)
* \[mcp-acl] policy does not return valid JSON-RPC response in case of error [#11192](https://github.com/gravitee-io/issues/issues/11192)
* Assign content policy doesn't support message.topic for kafka native API [#11194](https://github.com/gravitee-io/issues/issues/11194)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Fix performance degradation in 4.9 compared to 4.8  [#11211](https://github.com/gravitee-io/issues/issues/11211)
* Make 401 Error Details Available in Response [#11212](https://github.com/gravitee-io/issues/issues/11212)

**Console**

* API Mgmt Management Console task list takes too long to load [#11049](https://github.com/gravitee-io/issues/issues/11049)
* Debug Mode Enhancement: Increase Timeout & Implement Long-Poll UI [#11180](https://github.com/gravitee-io/issues/issues/11180)

**Helm Charts**

* Make 401 Error Details Available in Response [#11212](https://github.com/gravitee-io/issues/issues/11212)

**Other**
* OpenAPI Validation Policy fails with OAS 3.1 discriminator schemas [#10763](https://github.com/gravitee-io/issues/issues/10763)

</details>



## Gravitee API Management 4.10.6 - February 14, 2026
<details>

<summary>Bug Fixes</summary>

**Other**

* Automatic cleanup failure in commands table due to missing expired_at values [#11136](https://github.com/gravitee-io/issues/issues/11136)
  * Once this version applied, you should consider removing commands with null `expiredAt` attribute.  
</details>


 
## Gravitee API Management 4.10.5 - February 13, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* \[Protocol Mediation] subscription is not available in EL during PUBLISH and SUBSCRIBE phase [#11101](https://github.com/gravitee-io/issues/issues/11101)
* Error 503 and Thread Blocked from weighted_round_robin  [#11132](https://github.com/gravitee-io/issues/issues/11132)
* Debug Mode does not work with OAuth Plan on v4 APIs [#11142](https://github.com/gravitee-io/issues/issues/11142)
* Gateway - Secrets with long content  [#11144](https://github.com/gravitee-io/issues/issues/11144)
* LLM Proxy API with Gemini: function_response.response must be a JSON object but non-object values are sent as-is [#11147](https://github.com/gravitee-io/issues/issues/11147)
* LLM Proxy seems to add a fixed 30 seconds to the response time [#11160](https://github.com/gravitee-io/issues/issues/11160)

**Management API**

* Multiple PRIMARY_OWNERs after "Transfer Ownership" [#11045](https://github.com/gravitee-io/issues/issues/11045)
* Http Client Common Configuration Regression [#11159](https://github.com/gravitee-io/issues/issues/11159)

**Console**

* Missing license banner incorrectly show with a license containing only "agent-mesh" pack [#11127](https://github.com/gravitee-io/issues/issues/11127)
* Permission Denied on IPV4_ONLY=true [#11130](https://github.com/gravitee-io/issues/issues/11130)

**Portal**

* Portal-Next: Portal Navigation Items returning 401 for anon user [#11139](https://github.com/gravitee-io/issues/issues/11139)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* Request response times spike when health checks are performed [#11141](https://github.com/gravitee-io/issues/issues/11141)

**Other**

* \[gravitee-policy-callout-http] Allow to evaluate variables as Object [#11137](https://github.com/gravitee-io/issues/issues/11137)

</details>


 
## Gravitee API Management 4.10.4 - February 4, 2026
<details>

<summary>Bug Fixes</summary>

**Gateway**

* Error when request of vendor comes with X-Forwarded Header [#11097](https://github.com/gravitee-io/issues/issues/11097)

**Management API**

* Re: Unable to view log of API unless Instance READ permission is added to API Publisher [#11051](https://github.com/gravitee-io/issues/issues/11051)
* API promotion issue [#11117](https://github.com/gravitee-io/issues/issues/11117)

**Console**

* Re: Unable to view log of API unless Instance READ permission is added to API Publisher [#11051](https://github.com/gravitee-io/issues/issues/11051)

**Portal**

* Portal-Next: Unable to confirm user account [#11111](https://github.com/gravitee-io/issues/issues/11111)

**Other**

* \[Kafka Gateway] Azure Service Bus fails with higher ApiVersions [#11109](https://github.com/gravitee-io/issues/issues/11109)
* \[Kafka Gateway] Bad ApiVersions when gateway doesn't supports the min version of an api key [#11118](https://github.com/gravitee-io/issues/issues/11118)

</details>


 
## Gravitee API Management 4.10.3 - January 30, 2026
<details>

<summary>Bug Fixes</summary>

**Management API**

* Impossible to add a new group member [#11050](https://github.com/gravitee-io/issues/issues/11050)
* Prevent multiple primary owners through ownership transfer [#11102](https://github.com/gravitee-io/issues/issues/11102)

**Portal**

* Error while creating a backend-to-backend application in next gen portal [#11084](https://github.com/gravitee-io/issues/issues/11084)

**Other**

* SSL enforcement policy issue [#11009](https://github.com/gravitee-io/issues/issues/11009)
* Group Management follow-up (still broken in some places) [#11042](https://github.com/gravitee-io/issues/issues/11042)
* \[Kafka Gateway] Side effects on upstream connection when EL is used to configure SASL [#11103](https://github.com/gravitee-io/issues/issues/11103)

</details>

<details>

<summary>Improvements</summary>

**Management API**

* \[Perf] Improve APIM management API overall performance [#11088](https://github.com/gravitee-io/issues/issues/11088)

**Console**

* \[Policy Studio] Improve entrypoint / endpoint UI [#11059](https://github.com/gravitee-io/issues/issues/11059)
* Support outputSchema and annotation from recent MCP spec for MCP Tool Server [#11083](https://github.com/gravitee-io/issues/issues/11083)

</details>



## Gravitee API Management 4.10.2 - January 22, 2026

<details>

<summary>Bug Fixes</summary>

**Gateway**

* Double / when in the called url when using Service discovery plugin [#11076](https://github.com/gravitee-io/issues/issues/11076)

**Console**

* Change default color order of analytics dashboard [#11080](https://github.com/gravitee-io/issues/issues/11080)

**Portal**

* \[PORTAL] Filtering Problem [#11028](https://github.com/gravitee-io/issues/issues/11028)

**Other**

* Kafka gateway fails when older version of ApiVersions is provided [#11078](https://github.com/gravitee-io/issues/issues/11078)

</details>

<details>

<summary>Improvements</summary>

**Gateway**

* JAVA\_OPTS displays password parameters in gateway logs [#11073](https://github.com/gravitee-io/issues/issues/11073)

**Management API**

* JAVA\_OPTS displays password parameters in gateway logs [#11073](https://github.com/gravitee-io/issues/issues/11073)

</details>

## Gravitee API Management 4.10.1 - January 19, 2026

<details>

<summary>Bug Fixes</summary>

**Other**

* User is unable to use guard rails policy with debug mode [#11070](https://github.com/gravitee-io/issues/issues/11070)
* Gateway doesn't support older kafka versions [#11071](https://github.com/gravitee-io/issues/issues/11071)

</details>
