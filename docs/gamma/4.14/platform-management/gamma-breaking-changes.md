---
description: The breaking changes and deprecations in Gamma 4.13 and 4.14 that can affect an existing configuration, script, or integration. Review them before you upgrade.
---

# Breaking Changes and Deprecations

## Breaking changes

Here are the breaking changes for versions 4.X of Gamma, grouped by module. Gamma runs on API Management, so the changes to the Gateway, the Management API, the Automation API, the Developer Portal, and the Helm chart also apply to Gamma. For those changes, see the API Management [Breaking Changes and Deprecations](https://documentation.gravitee.io/apim/release-information/breaking-changes-and-deprecations) page.

### 4.14.0

#### API Management

**The Gateway and the Management API verify the Elasticsearch certificate**

From 4.14.0, the Gateway reporter and the Management API verify the certificate of an Elasticsearch cluster that they reach over `https`, including its host name. They use the truststore set in `ssl.truststore`, or the default truststore of the JVM. This applies to the analytics, decision records, and OpenTelemetry traces and logs. In 4.13, they accepted any certificate. If the certificate of your cluster is self-signed or signed by an internal authority, set a truststore before you upgrade, or set `ssl.trustAll: true` to keep the previous behavior. With Helm, set `es.ssl.truststore` or `es.ssl.trustAll`. See [Breaking Changes and Deprecations](https://documentation.gravitee.io/apim/4.14/release-information/breaking-changes-and-deprecations#elasticsearch-the-gateway-and-the-management-api-verify-the-cluster-certificate) in the API Management documentation.

#### Event Stream Management

**Only the members of a Cluster bind an API to it**

From 4.14.0, binding a Kafka Service or a Message API to a Cluster, or changing the connection that it uses, is limited to the members of the Cluster, directly or through one of its groups, and to organization administrators. In 4.13, permission to edit a Kafka Service was enough to bind it to a Cluster. Removing a binding needs no permission, and the membership check doesn't apply to Virtual Clusters. A save that binds an API to a Cluster that you're not a member of is refused with HTTP `403` and a message that names the Cluster, and the Cluster lists of the console offer the Clusters that you're a member of, plus the Cluster that the API already uses. This applies to imports and rollbacks too.

An API keeps the bindings that it already has, whoever edits it. Before you upgrade, add the users and the accounts that bind APIs to Clusters as members of those Clusters. See [Bind APIs to a cluster](../event-stream-management/kafka-infrastructure/clusters/manage-cluster-permissions.md#bind-apis-to-a-cluster).

**A Cluster that started APIs use can't be undeployed, deleted, or lose a connection**

From 4.14.0, undeploying a Cluster, and so deleting it, is refused while a started Kafka Service or Message API uses it, including a Kafka Service that reaches it through a deployed Virtual Cluster. A save or a deployment of the Cluster that removes a connection that such an API uses is refused too. Stopped APIs don't block these actions. The Management API answers HTTP `409` with the technical code `cluster.inUse`, and its message names up to three of the started APIs. In 4.13, a Cluster could be undeployed, then deleted, and lose a connection, while Kafka Services used it. Stop the APIs first. See [Manage clusters](../event-stream-management/kafka-infrastructure/clusters/manage-a-cluster.md#undeploy-a-cluster).

**Starting a Kafka Service or deploying a Virtual Cluster checks its Clusters**

From 4.14.0, starting or deploying a Kafka Service is refused while a Cluster that it uses isn't deployed, or the deployed Cluster doesn't have its connection. For a Kafka Service bound to a Virtual Cluster, the Clusters and connections of the backends are checked too. Deploying a Virtual Cluster is refused while the Cluster of one of its backends isn't deployed, or doesn't have the connection of the backend. Saving a Kafka Service whose endpoint you point at such a Cluster or connection is refused too. Using a Cluster of the wrong type is refused too. In 4.13, only the Virtual Cluster of a Kafka Service was checked, and these failures appeared when a client connected, as `Backend cluster not found` or `Connection not found`. Deploy the Cluster, with every connection that your APIs use, before you start them. See [Manage a Virtual Cluster](../event-stream-management/kafka-infrastructure/virtual-clusters/manage-a-virtual-cluster.md#deploy-and-undeploy).

#### Agent Management

**An A2A Proxy endpoint requires a `target`**

From 4.14.0, the endpoint configuration schema of an A2A Proxy requires `target`. A proxy without a target didn't work in 4.13 either, but saving it can now fail validation. Before you upgrade, check that each A2A Proxy endpoint sets a `target`.

**An OAuth2 plan of an LLM Proxy that checks scopes needs at least one scope**

From 4.14.0, when you turn on `checkRequiredScopes` on an OAuth2 plan of an LLM Proxy, `requiredScopes` must hold at least one scope. Separately, `requiredScopes` can't contain a blank entry, whether or not `checkRequiredScopes` is on. Gravitee refuses to save a plan that doesn't meet this, with the message `OAUTH2 plan with checkRequiredScopes=true requires a non-empty 'requiredScopes'.` or `OAUTH2 plan 'requiredScopes' must not contain blank entries.` In 4.13, an LLM Proxy plan accepted an empty list. MCP Proxy and A2A Proxy OAuth2 plans already applied this rule in 4.13.

Before you upgrade, review the OAuth2 plans of your LLM Proxies that turn on `checkRequiredScopes`. Add the scopes, or turn the option off.

**The environment `USER` role can read and update human-in-the-loop decisions**

From 4.14.0, the default environment role `USER` can read and update human-in-the-loop decisions, with the `HITL_DECISIONS` permission. New installations create the role with this permission, and the upgrade adds it to the `USER` role of every organization. Members with this role can see and decide pending approvals. In 4.13, the `USER` role had no permission on these decisions.

Before you upgrade, if you don't want the members of your `USER` role to decide approvals, plan to remove the permission from the role after the upgrade. Custom roles aren't changed.

#### Authorization Management

**PDP gateways need the `AUTHZ_PDP` permission**

From 4.14.0, creating, listing, and deleting policy decision point (PDP) gateways and their endpoints needs the `AUTHZ_PDP` permission on the environment, instead of `AUTHORIZATION`. Turning strict mode on or off needs the `UPDATE` action on `AUTHZ_PDP`. In 4.13, `AUTHORIZATION` guarded creating, listing, and deleting. Strict mode didn't exist in the 4.13 Authorization module.

During the upgrade, APIM copies `CREATE`, `READ`, and `DELETE` from `AUTHORIZATION` to `AUTHZ_PDP` on each custom environment role that holds `AUTHORIZATION`. It doesn't copy `UPDATE`, because `UPDATE` on `AUTHZ_PDP` also deploys and disables policies. The ADMIN role and the `GAMMA_AUTHZ_ADMIN` role already have every action.

After you upgrade, grant `UPDATE` on `AUTHZ_PDP` to the custom roles that must turn strict mode on or off.

**A search with a bare type no longer returns namespaced entities**

From 4.14.0, a subject or resource search in the authorization PDP service matches the type exactly. A search for `User` no longer returns the entities of type `ns::User`. In 4.13, it returned both.

Before you upgrade, update the clients that search for entities of a namespaced type to search for the full type, for example `ns::User`.

#### Edge Management

These Edge changes apply if you ran Edge daemons against a 4.13 Gateway.

**Daemon calls to the Edge endpoints are authenticated**

From 4.14.0, the Gateway authenticates every daemon call to its Edge endpoints, `/config`, `/heartbeat`, `/metrics`, and `/shadow-ai`. The Edge API sets the authentication in `daemonAuthentication`. It allows keyless access, mutual TLS (mTLS), or both. With mTLS only, the daemon must present a certificate that is enrolled for the environment and within its validity period, or the Gateway answers `401`. When the Edge API allows both, a daemon without a certificate is served as keyless, and a certificate that a daemon does present must be enrolled and valid. An Edge API without `daemonAuthentication` refuses every daemon call with `401`. In 4.13, these endpoints required no authentication.

The Edge metrics now carry the certificate that the daemon authenticated with, in `keyword_edge_certificate`.

Before you upgrade, check that the Edge API of each environment sets the authentication you want. If you use mTLS, enroll the certificates of your daemons first.

**Each environment serves one Edge API**

From 4.14.0, the Gateway serves at most one Edge API for each environment. If you deploy a second Edge API in an environment, the Gateway keeps the first and refuses the second. It also refuses an Edge API that belongs to no environment. In 4.13, the Gateway accepted several Edge APIs and served the last one deployed.

The Edge endpoints are now also available for each environment, at `/environments/{envId}/config`, `/heartbeat`, `/metrics`, and `/shadow-ai`.

If your Gateway serves several Edge APIs, the unscoped paths `/config`, `/heartbeat`, `/metrics`, and `/shadow-ai` no longer serve the last Edge API deployed. They serve the Edge API of the environment set in `edge.server.default_environment`, or of the environment with the ID `DEFAULT` if you don't set it. An empty value disables the unscoped paths. An unscoped call answers `404` if that environment has no Edge API. A Gateway that serves a single Edge API isn't affected.

The reporting endpoints, `POST /heartbeat`, `POST /metrics`, and `POST /shadow-ai`, answer `404` instead of `503` when no Edge API is deployed. A path that isn't in normal form, such as one that contains `..`, answers `400`.

Before you upgrade, undeploy all but one Edge API in each environment. If your Gateway serves several environments and none has the ID `DEFAULT`, set `edge.server.default_environment` to the environment that your daemons use.

**The Edge listener applies its TLS settings**

From 4.14.0, the Edge listener of the Gateway applies `edge.secured` and `edge.ssl.*`. In 4.13, it ignored them and always served plain HTTP.

If you set `edge.ssl.clientAuth` to `required`, the listener refuses every client certificate during the TLS handshake until at least one certificate is enrolled in Edge Management. It trusts an enrolled certificate only within its validity period.

Before you upgrade, review the `edge.secured` and `edge.ssl.*` settings that you added in 4.13. They now take effect.

**The Gateway fails to start when the Edge listener can't start**

From 4.14.0, the Gateway fails to start when the Edge listener can't start, for example because the port is in use or the keystore can't be read. The error is `Unable to start Edge HTTP server on port <port>`. In 4.13, the Gateway logged the error and started without the Edge listener.

Before you upgrade, check that the Edge port is free and that the keystore and truststore of `edge.ssl` are readable. The port is set with `edge.port`, and `edge.server.port` is still accepted but deprecated.

#### Observability

**COUNT on the LLM token and cost metrics counts requests**

From 4.14.0, **COUNT** on the six token and cost metrics of LLM traffic, **Sent token count**, **Received token count**, **Total token count**, **Sent token cost**, **Received token cost**, and **Total token cost**, gives the number of requests that carry the value, and **SUM** gives the total. On **Total token count** and **Total token cost**, **COUNT** counts the requests that carry at least one of their two values. In 4.13, **COUNT** gave the total. A new widget on one of these metrics starts on **SUM**.

A custom dashboard widget that reads **COUNT** on one of these metrics shows a number of requests after the upgrade. Before you upgrade, list the widgets of your custom dashboards that read **COUNT** on these metrics. After the upgrade, select **SUM** under **Measure** in each of them. See [Select the data on the Data tab](../agent-management/observe/dashboards/build-a-custom-dashboard.md#select-the-data-on-the-data-tab).

**AVG, MIN, MAX, and the percentiles leave out the requests without a value**

From 4.14.0, **AVG**, **MIN**, **MAX**, and the percentiles of a built-in metric leave out the requests that don't carry its value, as they do for an additional metric. In 4.13, they counted those requests as `0`. A widget that reads one of these measures shows different values after the upgrade when some requests don't carry the metric, and no value when none does.

**HTTP Errors and Edge Heartbeat Count now count only their own events**

From 4.14.0, **COUNT** on **HTTP Errors** counts the requests whose status is from 400 to 599, and **COUNT** on **Edge Heartbeat Count** counts heartbeat events only. In 4.13, they counted every request and every Edge Management event. A widget on one of these metrics shows lower values after the upgrade. A widget on **HTTP Errors** that already filters on the 4XX and 5XX status groups shows the same values as before.

### 4.13.0

#### API Management

**API notifications no longer list review, support, and rating events**

From 4.13.0, the API notification settings in Gamma no longer show the review, support, and rating events, because they serve only the Classic Developer Portal. These events still fire, and the notification settings that already select them keep them. To change them, use the API's notification settings in the Console.

#### Event Stream Management

**Connection events are selected one by one**

From 4.13.0, the **Reporter Settings** page of a Kafka Service replaces **Enable connection-metrics reporting** with **Connection events**, and **Enable event-metrics reporting** with **Aggregated metrics**. Under **Connection events**, you select **Connected**, **Disconnected**, and **Errors**. **Connected** and **Errors** are selected by default, which matches the 4.12 behavior. **Disconnected** writes a record when a connection closes cleanly, and roughly doubles the records a healthy Kafka Service writes.

In the log detail of a Kafka Service, the record that closes a connection shows when the connection opened and closed and how long it lasted, and **This connection** shows the requests it served for each operation. The request counts are written only when a connection closes cleanly, so select **Disconnected** to see them. If you select **Disconnected** without **Errors**, a connection that fails gets no closing record and appears open.

#### Agent Management

**LLM, MCP, and A2A Proxies no longer export as CRD or Terraform**

From 4.13.0, Gamma exports an LLM Proxy, MCP Proxy, or A2A Proxy only as a Gravitee API definition. The CRD and Terraform export options are removed for these proxies. The Console's export of these APIs is unchanged. Before you upgrade, update any process that exports these proxies from Gamma as CRD or Terraform.

**The Token Exchange Endpoint field is removed from MCP Proxies**

From 4.12.14 and 4.13.0, the OAuth2 generic identity provider form of the MCP Proxy creation flow no longer has a **Token Exchange Endpoint** field, and the plan security configuration of an MCP Proxy no longer has `tokenEndpoint`.

**LLM Routers are named LLM Proxies**

From 4.12.0, LLM Routers are named LLM Proxies in Gamma, and the Agent Management API serves them at `/llm-proxies`.

**Credentials no longer have usage surfaces**

The usage surfaces that credentials had in the 4.13 pre-releases are removed, from the credential forms and from the credential API. An upgrade from 4.12 isn't affected, because 4.12 has no usage surfaces.

#### Authorization Management

**Policy `kind` is optional and deprecated**

From 4.13.0, `kind` is optional when you create a policy with `POST /organizations/{organizationId}/environments/{environmentId}/modules/authz/policies`, and defaults to `GLOBAL`. In 4.12, it was required. `kind` has no effect on evaluation, and it's deprecated in the request, in the response, and as the `kind` filter of `GET /policies`. A policy created without a kind is stored as `GLOBAL`, so `GET /policies?kind=RESOURCE` doesn't return it. The kind of a policy is fixed when the policy is created.

Before you upgrade, update the scripts that create policies or list them by kind.

**The AuthZEN PDP policy follows the AuthZEN Authorization API 1.0**

From 4.13.0, the AuthZEN PDP policy follows the AuthZEN Authorization API 1.0. Its responses change as follows:

* A `400` or `503` response holds only an error object, `{"error":{"status":<code>,"message":"..."}}`, without a decision, context, results, or page.
* When the PDP is unreachable, times out, fails, or isn't ready, a single evaluation returns `503` with an error object, where it previously returned `200` with a deny decision. The new **PDP unavailable HTTP status** setting chooses `200` or `503`, and defaults to `503`. **Cold-start HTTP status** now also defaults to `503`, where it defaulted to `200`. To keep the 4.12 behavior, set both to `200`.
* With `deny_on_first_deny` or `permit_on_first_permit`, a batch evaluation returns fewer results than items when it stops early.
* An item that carries its own `context` no longer inherits the top-level context.
* An invalid item in a batch evaluation returns `{"decision": false, "context": {"reason": "invalid_request", ...}}` within a `200` response, where the whole batch previously returned `400`.
* Responses are always `application/json`, echo the `X-Request-ID` header, and always return `page.next_token`.

Before you upgrade, review how your AuthZEN clients handle errors, unavailable PDPs, and batch evaluations.

**Authorization decisions are written to the `gravitee-decisions` indices**

From 4.13.0, the Elasticsearch reporter writes authorization decisions to `gravitee-decisions-YYYY.MM.DD`, or to `gravitee-decisions` with ILM-managed indices. The `gravitee` prefix follows the reporter's index name. The `authz-decisions` index, template, and ILM policy of the 4.13 pre-releases are removed. The File, TCP, and Gravitee Cloud reporters label each decision with `"type": "decisions"`. To apply an ILM policy, set `reporters.elasticsearch.lifecycle.policies.decisions`, or `es.lifecycle.policies.decisions` in the Helm chart. It applies to the indices created after you set it.

**An entity's `source` can't be a value reserved for a Gravitee sync**

From 4.13.0, the Management API validates the `source` of an entity that you write with `POST /organizations/{organizationId}/environments/{environmentId}/modules/authz/entities` or `POST /organizations/{organizationId}/environments/{environmentId}/modules/authz/entities/_bulk`. In 4.12, `source` accepted any value. A missing or blank `source` is stored as `local`.

From 4.13.0 to 4.13.13, and from 4.14.0 to 4.14.3, `source` accepts only `local` and `gravitee-catalog`. From 4.13.14 and 4.14.4, `source` accepts any value except the values reserved for Gravitee syncs: a value that starts with `gravitee` or `scim.`, and the exact values `apim` and `automation`. `gravitee-catalog` is the one exception to the `gravitee` prefix and is accepted. A rejected value returns `400`, or a per-item error in a bulk import.

A write with another `source` takes over an entity stored with a different `source`, unless a System for Cross-domain Identity Management (SCIM) directory owns the entity.

Before you upgrade, update the integrations that set `source` to a reserved value. To record which integration wrote an entity, set `source` to the name of the integration, or use an entity attribute.

#### Edge Management

**The Edge Reactor keeps its 4.12 behavior**

4.13.0 ships the same Edge Reactor as 4.12. Its endpoints aren't secured by API plans, and a listener that fails to start, for example because its port is in use or its keystore can't be read, is logged and skipped without stopping the node. The reactor reads its port only from `edge.server.port`, which defaults to `18093`. The `edge.port`, `edge.host`, `edge.secured`, and `edge.ssl` settings, and the `gateway.edge.port` and `gateway.edge.ssl` values of the Helm chart, have no effect in 4.13.

A later release secures Edge APIs with API plans, so an Edge API with no plan becomes unreachable and returns `401`. In that release, a listener that fails to start stops the node, and `edge.server.port` is deprecated in favor of `edge.port`. Before you upgrade to that release, provision a plan for each Edge API.

#### Observability

**Custom dashboards belong to a module**

From 4.13.0, each custom dashboard belongs to a module. The dashboard lists of API Management, Agent Management, and Authorization Management show only the dashboards of their own module. A dashboard created without a module in a 4.13 pre-release doesn't appear in any of these lists. The observability API still returns it when you list dashboards with no `module` parameter, at `GET /gamma/organizations/{orgId}/environments/{envId}/observability/dashboards`. An upgrade from 4.12 isn't affected, because 4.12 has no custom dashboards to move.

**The Request URI log filter matches by prefix**

From 4.13.0, the **Request URI** log filter offers only the starts with operator, and matches the start of the request URI. It accepts the `*`, `?`, and `\` wildcards. In 4.12, the filter was named **HTTP Path** and offered only the equals operator. The observability logs search still accepts `EQ` on `URI`, as a deprecated alias of `STARTS_WITH`. Before you upgrade, check the scripts that search logs with an exact URI, because the search now also returns the requests whose URI starts with it.

**`facetSize` is replaced by `limit`, which counts across the whole time range**

From 4.13.0, the analytics time series request, `POST /gamma/organizations/{orgId}/environments/{envId}/observability/analytics/time-series`, takes `limit` to set how many values to return. `facetSize` is a deprecated alias of `limit`, and `limit` wins when a request sends both. The meaning also changes. In 4.12, `facetSize` capped the values in each time bucket. In 4.13, `limit` picks the top values over the whole time range, so every bucket shows the same values. A `limit` above `100` returns `400`.

Before you upgrade, update the scripts that send `facetSize`, and check the charts that rely on each bucket showing its own top values.

## Deprecated functionality

Here is the deprecated functionality for versions 4.X of Gamma, grouped by module.

### 4.14.0

#### API Management

**Alpine Linux images of the Gateway and the Management API are deprecated**

From 4.14.0, the `graviteeio/apim-gateway` and `graviteeio/apim-management-api` images are also published with an `-alpine` suffix: `<version>-alpine`, `<major>.<minor>-alpine`, and, for the latest release, `<major>-alpine` and `latest-alpine`. Each `-alpine` tag points to the same image as the matching tag without a suffix.

The March 2027 release of APIM moves the tags without a suffix, including `<major>` and `latest`, to the Debian image that the `-debian` tags already publish. The June 2027 release stops publishing Alpine Linux images of the Gateway and the Management API. The APIM Console and Developer Portal images aren't affected and stay on Alpine Linux.

To stay on Alpine Linux until then, replace each tag without a suffix with its `-alpine` tag, for example `graviteeio/apim-gateway:4.14-alpine`. To move to Debian, use the `-debian` tags, which the APIM Helm chart already uses by default. Before you switch, check how the Debian image differs:

* `JAVA_HOME` isn't set. The JRE is in `/usr/lib/jvm/temurin-25-jre-<arch>`, for example `/usr/lib/jvm/temurin-25-jre-amd64`, instead of `/opt/java/openjdk`.
* The Java truststore is `/etc/ssl/certs/adoptium/cacerts`. It's regenerated from the system certificates by `update-ca-certificates`.
* `jattach`, `ps`, and `wget` aren't installed. `curl` is.
* The image is about 40 MB larger to download and about 185 MB larger on disk.

For more information about the image variants, see [Self-host with Docker](https://documentation.gravitee.io/apim/self-hosted-installation-guides/docker#image-variants) in the API Management documentation.

### 4.13.0

#### API Management

**v2 APIs are deprecated**

From 4.13.0, v2 APIs are deprecated. The October 2027 release of APIM removes them. Migrate your v2 APIs to v4 before you upgrade to that release. For more information, see [v2 API Deprecation and Migration to v4](https://documentation.gravitee.io/apim/release-information/v2-api-deprecation) and [Migrate APIs](https://documentation.gravitee.io/apim/create-and-configure-apis/create-apis/migrate-apis).
