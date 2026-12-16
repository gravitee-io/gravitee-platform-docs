---
description: Breaking changes across the 4.x releases, and what to change before you upgrade Access Management 4.15. Browse the ones affecting your version.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/getting-started/install-and-upgrade-guides/breaking-changes-for-access-management
---

# Breaking Changes for Access Management

## Breaking changes from 4.X

Here are the breaking changes from versions 4.X of Gravitee.

### 4.15.0

Check these changes before you upgrade to AM 4.15.0.

**Certificate-based authentication needs a trusted callback host and a CSRF token**

AM 4.15 ships version 3.0.0 of the certificate-based authentication (CBA) plugin. The plugin has the following changes:

* The gateway accepts the CBA login callback only when the callback host is a domain virtual host, or a host listed in `auth.cba.trustedCallbackHosts`. If a domain has no virtual host and no trusted host, the gateway rejects every CBA login for that domain with `Invalid callback URL`. At startup, the gateway logs `CBA callbacks for domain <name> will be rejected` for each such domain.
* The CBA login form must send a CSRF token. If a custom `cba_login` template doesn't include the token field, the gateway rejects the login and shows `Your session expired, please try again.`

Action Required: Complete the applicable actions in the following list:

* If a domain uses CBA without virtual hosts, add the host that users use to reach the AM login page to `auth.cba.trustedCallbackHosts` in the gateway `gravitee.yml`. For more information, see [Certificate Based Authentication](../../guides/login/certificate-based-authentication.md#gateway-settings).
* If you customized the `cba_login` template on a domain, on an application, or in a theme, add this field inside the form:

    ```html
    <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
    ```

The default `cba_login` template already contains the field.

**`jwt.secret` must be a strong secret**

The Management API and the AM Gateway refuse to start when `jwt.secret` is missing, is the former default value, or is shorter than 32 bytes. The error message names the rule that failed. The `gravitee.yml` files of the distribution and the Helm chart no longer contain a value for `jwt.secret`. The Helm chart fails to render when `api.jwt.secret` or `gateway.jwt.secret` is the former default value or is shorter than 32 bytes. The Docker Compose file requires the `GRAVITEE_JWT_SECRET` environment variable.

AM signs user sessions with this secret. The AM Gateway also uses it as the key of its default HMAC certificate. This certificate signs the tokens of applications that don't select a certificate. When you change the value, all user sessions become invalid, and users must log in again. Tokens that the default certificate signed before the change also become invalid.

Action Required: Before you upgrade, set `jwt.secret`, or the `GRAVITEE_JWT_SECRET` environment variable, to a random value of at least 32 bytes. Use the same value on the Management API and the AM Gateway. For example, run `openssl rand -hex 32` to create a value. For more information, see [Configure a Production-ready AM Environment](configure-a-production-ready-am-environment.md).

**Access tokens use the `at+jwt` type**

The AM Gateway signs access tokens with the `typ` header `at+jwt`, as defined in RFC 9068, instead of `JWT`. Access tokens issued before the upgrade keep `JWT` and stay valid. Some JWT libraries accept only `JWT` by default, for example the Nimbus `DefaultJWTProcessor`.

Action Required: Before you upgrade, ensure that your resource servers accept `at+jwt`. To keep `JWT`, set `handlers.oauth2.accessToken.atJwt.enabled` to `false` in the AM Gateway `gravitee.yml`. With `JWT`, AM can't tell an access token from an ID token, so AM accepts an access token of the same application as an `id_token_hint`.

**Silent re-authentication accepts only an ID token issued to the requesting application**

When silent re-authentication is enabled, the AM Gateway accepts an `id_token_hint` only when the following conditions are true:

* The `aud` claim contains the `client_id` of the request.
* The `domain` claim, if present, names the security domain of the request.
* The token isn't an access token with the `at+jwt` type.

If a check fails, AM ignores the hint, and a `prompt=none` request without a session gets the `login_required` error. The CIBA authentication endpoint applies the same checks and returns `invalid_request`.

Action Required: If an application sends an ID token issued to another application, or an access token, as `id_token_hint`, change it to send an ID token issued to itself.

**SAML 2.0 identity provider checks more of the SAML response**

The SAML 2.0 identity provider checks the status, the destination, the recipient, the audience, and the issuer of the SAML response. It still checks the signature and the dates. The maximum date validation tolerance is 300 seconds. For the full list of checks, see [Add a SAML 2.0 identity provider](../../guides/identity-providers/enterprise-identity-providers/saml-2.0.md#validation-of-the-saml-response).

Action Required: If a reverse proxy is in front of the AM Gateway, ensure that it forwards the `X-Forwarded-*` headers. The `Recipient` and the `Destination` of the response must match the callback URL that AM resolves from the request. If the proxy drops these headers, SAML logins fail. If you set **Date Validation Tolerance** above 300 seconds, AM uses 300 seconds.

**Automation API turns off the "Allow applications to grant all tool scopes" setting when it is missing**

An Automation API PUT request on a domain that doesn't include `allowAllToolScopes` in the `oidc` block turns the setting off. With the setting off, MCP tool scopes follow the scope settings of the application and need user consent. For more information, see [MCP Servers](../../guides/mcp-servers/README.md#tool-scope-handling).

Action Required: If you manage domains with the Automation API, for example with Terraform, and a domain must keep the setting on, add `allowAllToolScopes: true` to the `oidc` block.

#### **Prometheus: The Vert.x 3 metric names are removed**

From 4.15.0, the AM Gateway and the AM Management API ignore `services.metrics.prometheus.naming.version: 3.10`. They log the warning `Metric names version 3.10 is no longer supported and is ignored, default metric names are used` at startup, and the Prometheus metrics keep their current names. For example, `vertx_http_server_requestCount_total` becomes `vertx_http_server_requests_total`, and `vertx_http_server_responseTime_seconds` becomes `vertx_http_server_response_time_seconds`. No error is raised, so dashboards and alerts that use the Vert.x 3 names stop receiving data.

Action Required: If you set `naming.version` to `3.10`, update the dashboards and alerts that use the Vert.x 3 names, and then remove the setting before you upgrade. For more information, see [Monitoring](../configuration/configure-monitoring.md).

### 4.14.5

**Silent re-authentication accepts only an ID token issued to the requesting application**

When silent re-authentication is enabled, the AM Gateway accepts an `id_token_hint` only when its `aud` claim contains the `client_id` of the request. If the check fails, AM ignores the hint, and a `prompt=none` request without a session gets the `login_required` error. The CIBA authentication endpoint returns `invalid_request` for an `id_token_hint` issued to another application.

Action Required: If an application sends an ID token issued to another application as `id_token_hint`, change it to send an ID token issued to itself.

### 4.14.2

**SAML 2.0 identity provider checks more of the SAML response**

The SAML 2.0 identity provider checks the status, the destination, the recipient, and the audience of the SAML response. It still checks the signature and the dates. The maximum date validation tolerance is 300 seconds. For the full list of checks, see [Add a SAML 2.0 identity provider](../../guides/identity-providers/enterprise-identity-providers/saml-2.0.md#validation-of-the-saml-response).

Action Required: If a reverse proxy is in front of the AM Gateway, ensure that it forwards the `X-Forwarded-*` headers. The `Recipient` and the `Destination` of the response must match the callback URL that AM resolves from the request. If the proxy drops these headers, SAML logins fail. If you set **Date Validation Tolerance** above 300 seconds, AM uses 300 seconds.

**Groovy policy**

Scripts that read object field with obj["key"] may fail. The fix is to use obj.get("key")


### 4.14.1

**Client URI fetching blocks non-public addresses**

The AM Gateway no longer fetches `jwks_uri`, `request_uri`, or `sector_identifier_uri` documents that resolve to non-public addresses, such as loopback, private, and link-local addresses. It doesn't follow redirects for these requests. The gateway returns an error without making the request. It returns `invalid_client` on the token endpoint, `invalid_request_uri` on the authorization endpoint, and `invalid_client_metadata` on dynamic client registration. For example, a `private_key_jwt` client whose `jwks_uri` points to an internal Kubernetes service fails with `invalid_client`.

Action Required: If your clients use internal URLs, set `security.oidc.http.client.allowPrivateIpAddress` to `true` in `gravitee.yml`. For `jwks_uri`, you can instead configure the client's keys inline as a JSON Web Key Set (JWKS). See [Configure client URI fetching](../configuration/configure-am-gateway/README.md#configure-client-uri-fetching).

### 4.14.0

Check these changes before you upgrade to AM 4.14.0.

#### **The Helm chart no longer deploys MongoDB**

From 4.14.0, the AM Helm chart no longer deploys MongoDB. It drops its `mongodb-replicaset` dependency, which ran a `bitnamilegacy/mongodb` image by default. If your values don't set `mongodb-replicaset.enabled` to `true`, this change doesn't affect you.

If your values set `mongodb-replicaset.enabled` to `true`, the upgrade to 4.14.0 removes the StatefulSet and the services that ran this MongoDB. The chart ignores the `mongodb-replicaset` section. While `mongodb-replicaset.enabled` is still `true`, `helm install` and `helm upgrade` print a warning that starts with `WARNING: The MongoDB subchart (mongodb-replicaset) has been removed`.

Action Required: Before you upgrade AM, move your data to a MongoDB that runs outside the chart. For the ways to copy the data, see [Backup Methods for a Self-Managed Deployment](https://www.mongodb.com/docs/manual/core/backups/). Point `mongo.uri`, `mongo.servers`, or `mongo.dbhost` at the new MongoDB, and then remove the `mongodb-replicaset` section from your values. For more information, see [Deploy in Kubernetes](deploy-in-kubernetes.md#mongo).

#### **Prometheus: The Vert.x 3 metric names are deprecated**

`services.metrics.prometheus.naming.version: 3.10` is deprecated. This setting exposes the Prometheus metrics of the AM Gateway and the AM Management API under their Vert.x 3 names. AM 4.15.0 removes it, and the metrics then keep their current names whatever the setting is. For example, `vertx_http_server_requestCount_total` becomes `vertx_http_server_requests_total`, and `vertx_http_server_responseTime_seconds` becomes `vertx_http_server_response_time_seconds`.

Action Required: If you set `naming.version` to `3.10`, update the dashboards and alerts that use the Vert.x 3 names, and then remove the setting before you upgrade to 4.15. For more information, see [Monitoring](../configuration/configure-monitoring.md).

### 4.13.0

#### **Removal of Application-Level Password Policy**

The application-level password policy (deprecated since version 4.4.0) has be officially removed.

Action Required: If you are currently using this feature, you must transition to one of the following configurations before upgrading to AM 4.13 or higher:

 * Define password policies and link them directly to your Identity Providers.
 * Implement a default password policy at the Domain level.

AM doesn't migrate application-level password policies or warn about them during the upgrade. A `passwordSettings` value sent when you update an application is ignored.

#### **Automation API rejects a data plane change on an existing security domain**

A domain `PUT` to the Automation API that names a different `dataPlaneId` for an existing security domain is now rejected with `400` and the message `Once domain is created, [dataPlaneId] cannot be changed.` Before 4.13, the request succeeded and the new value was ignored.

Action Required: Before you upgrade AM, set `dataPlaneId` in each security domain definition to the data plane the security domain already uses.

#### **Token exchange checks the type of the tokens the security domain issued**

A token exchange now fails when it presents a token issued by the security domain as `subject_token` or `actor_token` with a token type the token doesn't have. For example, an access token declared as an ID token fails, and so does an ID token declared as an access token. The request is rejected with `400`, `invalid_request`, and the message `The presented token is not of type <declared type>`. Before 4.13, the token was accepted.

Action Required: Before you upgrade AM, make sure that every client sends the `subject_token_type` and the `actor_token_type` of the tokens it exchanges.

#### **Trusted issuers no longer fetch keys from unsecured or private JWKS URLs**

AM now fetches the keys of a trusted issuer under the key retrieval settings of the security domain. It refuses a JWKS URL that uses `http://`, or whose host resolves to a private, loopback, or link-local address. Token exchanges that present a token of that issuer then fail. Before 4.13, AM fetched such URLs.

Action Required: Before you upgrade AM, move the JWKS endpoint of each trusted issuer to an `https://` URL on a public address. Otherwise, after the upgrade, turn on **Allow unsecured HTTP JWKS URLs** or **Allow JWKS URLs resolving to private IP addresses** on the **Key retrieval** tab of the **Trusted Domains** page. See [Manage Trusted Domains](../../guides/manage-trusted-domains.md#limit-how-keys-are-fetched).

#### **MongoDB subchart is deprecated**

From 4.13.0, the `mongodb-replicaset` subchart of the AM Helm chart is deprecated, and AM 4.14.0 removes it. It runs a `bitnamilegacy` image that no longer receives security updates. The subchart is disabled by default, and a deployment that uses an external MongoDB isn't affected.

If you enable the subchart, move your data to a MongoDB instance deployed outside the chart before you upgrade to 4.14.0. Point `mongo.*` at the new instance, and then set `mongodb-replicaset.enabled` to `false`. For more information, see [Deploy in Kubernetes](deploy-in-kubernetes.md).

#### **Trusted issuers become trusted domains**

From 4.13.0, the trusted issuers of token exchange and the SPIFFE trust domains are both managed as trusted domains. In the Console, the **Trust Domains** page is renamed **Trusted Domains**, and the **Trusted Issuers** tab of the token exchange settings is removed. The token exchange settings link to **Trusted Domains** instead. On the first Management API startup after the upgrade, each trusted issuer of a security domain becomes a trusted domain. An issuer longer than 512 characters isn't migrated, and the Management API logs a warning.

The Management API serves trusted domains at `/organizations/{organizationId}/environments/{environmentId}/domains/{domain}/trusted-domains`. The `/domains/{domain}/trust-domains` endpoints and the `tokenExchangeSettings.trustedIssuers` field of the security domain are deprecated, and still work:

* A `GET` of the security domain builds `trustedIssuers` from the trusted domains. A trusted domain whose keys are an inline JWK set appears without a key resolution method.
* A `PUT` or `PATCH` of the security domain with `trustedIssuers` creates, updates, or removes trusted domains to match the list. An issuer left out of the list is no longer trusted. A trusted domain that also serves SPIFFE keeps it, and only its token exchange is turned off. Sending `trustedIssuers` as `null`, or leaving it out, changes nothing.

AM 4.12 Gateways and Management APIs read only the `trustedIssuers` list, so a 4.13 Management API keeps it up to date for them. The list leaves out the trusted domains whose keys are an inline JWK set, so these aren't trusted by a 4.12 Gateway or after a rollback to 4.12.

Action Required: Before you upgrade AM, review the scripts that update `trustedIssuers` with `PUT` or `PATCH`, because an issuer they leave out is no longer trusted. After the upgrade, manage trusted issuers through the trusted domains API or the **Trusted Domains** page. Don't create trusted domains with an inline JWK set until every Gateway runs 4.13.

#### **Claim mappings are removed from token exchange**

The claim mappings that the token exchange settings had in the 4.13 pre-releases are removed, from the security domain and the application settings. To add claims to exchanged tokens, use **Custom claims** on the **Tokens** tab of the application. An upgrade from 4.12 isn't affected, because 4.12 has no claim mappings.

#### **The credentials of the default reporter are always hidden**

From 4.13.0, the configuration of the default reporter always shows `********` in place of its credentials: the `uri` of the **MongoDB Reporter**, and the `password` of the **JDBC Reporter**. In 4.9.33, 4.10.24, 4.11.18, and 4.12.8 and later, the `legacy.reporters.default.plaintextSensitiveData` setting, `true` by default, kept them in plain text. 4.13 ignores this setting.

Action Required: Before you upgrade AM, make sure that no script or process reads the database credentials from the configuration of the default reporter.

#### **The Gateway manages its own database schema with JDBC**

From 4.13.0, the Management API manages only the schema of the management repository. The Gateway manages the schemas of the gateway and OAuth2 repositories with Liquibase. In the Helm chart, `gateway.liquibase.enabled` now defaults to `true`, where it defaulted to `false`.

The `gravitee.yml` of the Gateway distribution still sets `liquibase.enabled` to `false`.

Action Required: Before you upgrade an AM installation that uses a JDBC repository, make sure that Liquibase runs on the Gateway. With Helm, remove any `gateway.liquibase.enabled: false` from your values. Otherwise, set `liquibase.enabled` to `true` in the `gravitee.yml` of the Gateway.

#### **Management API objects of another security domain return `404`**

From 4.13.0, the Management API returns `404` when the path names an object that belongs to another security domain or organization. Before 4.13, some of these requests returned `400` with a message such as `Certificate does not belong to domain`. This applies to reading, updating, and deleting:

* Certificates, at `/domains/{domain}/certificates/{certificate}`, and their keys.
* Authentication device notifiers, bot detections, device identifiers, extension grants, factors, reporters, scopes, and resources of a security domain.
* Reporters of an organization, at `/organizations/{organizationId}/reporters/{id}`.

Deleting a reporter that doesn't exist now returns `404`. Before 4.13, the request succeeded.

`GET /organizations/{organizationId}/groups/{group}/members` now returns only the users of that organization, without their `password` field. The responses of `POST /organizations/{organizationId}/users/bulk` also no longer carry a `password` field.

Action Required: Before you upgrade AM, update the scripts that expect `400` for these requests, or that read `password` from these responses.

#### **A 4.13 Management API with 4.12 Gateways broke default identity provider login**

With a MongoDB repository, several data planes, and `repositories.system-cluster` set to `gateway`, a 4.13 Management API running with 4.12 Gateways broke login with the default identity provider. This is fixed.

#### **The trust domains API and the trusted issuers field are deprecated**

From 4.13.0, the `/domains/{domain}/trust-domains` endpoints of the Management API and the `tokenExchangeSettings.trustedIssuers` field of the security domain are deprecated. A later release removes them.

Action Required: Move your scripts to the `/domains/{domain}/trusted-domains` endpoints.

### 4.12.0

**Java 25 runtime requirement**

Gravitee AM 4.12 now runs on Java 25. If you deploy AM using the distribution ZIP file or the RPM package, ensure a JRE 25 is installed and available in your environment before you upgrade AM.

The Groovy Policy has been upgraded to Groovy 4.

Action Required: If you are using Groovy scripts within your domain or application flows, review them for compatibility before you upgrade AM. You might need to update classes and methods defined in your allowlist or whitelist to align with Groovy 4 specifications.

**Upgrade to Eclipse Vert.x 5**

Gravitee AM now runs on Eclipse Vert.x 5. If you develop custom plugins, make sure they are compatible with this new version before you upgrade AM because APIs and behaviors might have changed between Vert.x versions.

Due to this change, you must upgrade the following AM plugins:
* `gravitee-am-identity-provider-ldap`: 3.0.0
* `gravitee-am-identityprovider-azure-ad`: 3.0.0
* `gravitee-am-identityprovider-franceconnect`: 4.0.0
* `gravitee-am-gateway-handler-saml2-idp`: 5.0.0
* `gravitee-am-factor-fido2`: 4.0.0
* `gravitee-am-authenticator-cba`: 2.0.0
* `gravitee-am-resource-sfr`: 2.0.0
* `gravitee-am-resource-http`: 5.0.0
* `gravitee-am-resource-http-factor`: 5.0.0
* `gravitee-am-resource-orange-contact-everyone`: 2.0.0
* `gravitee-am-identityprovider-cas`: 5.0.0
* `gravitee-am-identityprovider-http-flow`: 5.0.0


**Resend code on MFA challenge screen**

The behavior of the MFA challenge screen has changed. Before the 4.12 release, refreshing the page would invalidate (end) the existing code. From 4.12, resending a code is handled explicitly through the resend option. If you use a custom MFA challenge template, it might need to be updated to take advantage of this feature. Refer to the [reference template](https://github.com/gravitee-io/gravitee-access-management/tree/4.12.x/gravitee-am-gateway/gravitee-am-gateway-handler/gravitee-am-gateway-handler-core/src/main/resources/webroot/views/mfa_challenge.html#L93) for the expected markup.

**[Deprecation Notice] Removal of Application-Level Password Policy**

The application-level password policy, which has been deprecated since version 4.4.0, will be officially removed in AM 4.13.

Action Required: If you are currently using this feature, you must transition to one of the following configurations before upgrading to AM 4.13 or higher:

 * Define password policies and link them directly to your Identity Providers.
 * Implement a default password policy at the Domain level.

### 4.11.0

**Modified Token Signing Behavior**

Previously, a certificate loading error would trigger an automatic fallback to HMAC signing. This behavior is disabled by default in AM 4.11. (see [Domain certificate fallback](../../guides/certificates/configure-domain-certificate-fallback.md))

To restore this legacy behavior, update your `gravitee.yaml`:

```yaml
applications:
  signing:
    fallback-to-hmac-signature: false
```

### 4.10.0

#### Optimized Audit Logging for Client Authentication

To improve Gateway performance and reduce log storage overhead, The record of client events in the audit logs such as token requests and introspection have been optimized.

* **Conditional Logging:** From 4.10, successful client authentication attempts are filtered out of the audit logs by default.
* **Security Focus:** Failed authentication attempts continue to be logged in full, ensuring that potential unauthorized access or configuration issues remain visible to administrators.
* **(Optional) Full Traceability:** If your compliance requirements necessitate logging every successful authentication, the previous behavior can be restored through configuration.

**Configuration Update**

To enable audit logs again for successful client authentications, update the following property in your `gravitee.yaml`:

```yaml
reporters:
  audits:
    clientAuthentication:
      success:
        enabled: true        
```

#### **Enhanced Introspection with Audience (aud) Support**

The OAuth2 Introspective endpoint has been updated to include the `aud` (audience) claim in its response. This enhancement allows Resource Servers such as the new MCP Servers to verify that a token was specifically intended for them. This update strengthens the security of the token validation process.

**Compatibility Toggle**

While this change improves security, we recognize it may impact existing deployments that do not expect the `aud` claim in the introspection response ([Issue #3111](https://github.com/gravitee-io/issues/issues/3111)). To ensure a smooth transition, we have included a configuration toggle to disable this behavior if necessary.

The `handlers.oauth2.introspect.allowAudience` setting defaults to `true`, so every introspection response includes the `aud` claim from AM 4.10.0 onward. Before AM 4.10.0, the `aud` claim was always removed from the introspection response. If token validation by resource servers or backend APIs starts failing after an upgrade to AM 4.10.0 or later because they don't expect or don't accept the `aud` claim, set the toggle to `false` to restore the previous response content. The toggle only controls the presence of the `aud` claim. It doesn't change the `active` value or any other introspection field.

To remove the `aud` claim from the introspection response, update your `gravitee.yaml` with the following configuration:

```yaml
handlers:
  oauth2:
    introspect:
      allowAudience: false
```

### 4.9.0

#### Gateway performance in 4.9.0

AM 4.9.0 introduced additional thread context switching in policy execution, which degrades Gateway performance on flows that execute policies, including token requests. AM 4.9.1 removes the extra context switching. Releases before 4.9.0 aren't affected, and neither are 4.10.0 and later. If you run AM 4.9.0, upgrade to AM 4.9.1 or later.

#### MongoDB search on User profiles

Starting with AM versions 4.5.20, 4.6.14, 4.7.8, and 4.8.1, GitHub issue [10573](https://github.com/gravitee-io/issues/issues/10573) was implemented to mitigate performance problems with user search requests on MongoDB. This was achieved by introducing a new option to disable case-insensitive regex search when the SCIM operators `sw`, `ew` or `co` are used.

In version 4.9.0, this option is enabled by default, making MongoDB queries for SCIM and user searches on the Management API case-sensitive. To revert to the previous behavior of case-insensitive searches, you must explicitly configure this option in the `gravitee.yaml` file:

```
legacy:
  mongodb:
    regexCaseInsensitive: true
```

Alternatively, you can specify this option as an environment variable:

```
gravitee_legacy_mongodb_regexCaseInsensitive=true
```

#### Resource HTTP Factor

The version 4.0 of the resource plugin [gravitee-am-resource-http-factor](https://download.gravitee.io/#graviteeio-ee/am/plugins/resources/gravitee-am-resource-http-factor/) has been released. This version requires AM 4.9.0 or later. The version 3.0 of the resource http factor plugin remains compatible with AM 4.9.0.

### 4.7.0

**Domain Creation**

To create a Security Domain via the Management REST API, the `dataPlaneId` attribute is mandatory. Even if multi-data plane capabilities are not being utilized, this attribute must still be specified with the value set to "default".

**Identity Provider**

To update an IdentityProvider with the Management REST API, the `type` attribute is mandatory.

**Extension Grant**

To update an ExtensionGrant plugin via the Management REST API, the `type` attribute is mandatory.

**AccountLinking Policy**

The AccountLinking policy has been updated to version 2.0.0 to be compatible with AM 4.7.0.

{% hint style="danger" %}
versions 1.x of AccountLinking policy are not compatible with AM 4.7.0
{% endhint %}

**AWS CloudHSM Plugin**

The AWS CloudHSM plugin has been updated to version 2.0.0 to be compatible with AM 4.7.0.

{% hint style="danger" %}
versions 1.x of AWS CloudHSM plugin are not compatible with AM 4.7.0
{% endhint %}

### 4.5.0

**Redirect Uris**

When you create or update an application, `redirect_uris` is required with the following types:

* WEB
* NATIVE
* SPA

**Token generation**

Before this update, the `sub` claim represented the user internalID.

With this update, the `sub` value is an opaque value, which is based on the user externalId and the identity provider identifier. As per the requirement of the OIDC specification, even if this value is opaque, it remains the same for a user across multiple token generations.

{% hint style="info" %}
For all domains that you created in previous versions, the `sub` claim remains the user internalId.
{% endhint %}

**Repositories**

Before this update, the following entities were managed by the `oauth2` scope and the `management` scope:

* ScopeApproval
* AuthenticationFlowContext
* LoginAttempts
* RateLimit
* VerifyAttempt

Also, you defined the settings related to the repositories at the root level of the `gravitee.yaml` with the scope name as the section name:

{% code lineNumbers="true" %}
```yaml
management:
  type: mongodb
  mongodb: 
    uri: ...
    
oauth2:
  type: mongodb
  mongodb: 
    uri: ...
```
{% endcode %}

With this update, there is a new repository scope named `gateway`, which manages these entities instead of the `oauth2` scope and the `management` scope. As the `gateway` scope manages the ScopeApproval, if you defined two different databases for the `management` and the `oauth2` scope, configure the `gateway` to target the same database as `oauth2`.

Also, a `repositories` section has been introduced to identify the settings related to the repository layer:

{% code lineNumbers="true" %}
```yaml
repositories:
  management:
    type: mongodb
    mongodb: 
      uri: ...
    
  oauth2:
    type: mongodb
    mongodb: 
      uri: ...
  
  gateway:
    type: mongodb
    mongodb: 
      uri: ...
```
{% endcode %}

{% hint style="info" %}
If you use the environment variable to provide database settings, complete the following actions:

* adapt the variable name to include the "repositories" keyword, for example:\
  `GRAVITEE_MANAGEMENT_TYPE=... => GRAVITEE_REPOSITORIES_MANAGEMENT_TYPE=...`
* add the settings for the gateway scope\
  `GRAVITEE_GATEWAY_TYPE=... => GRAVITEE_REPOSITORIES_GATEWAY_TYPE=...`
{% endhint %}

### 4.0.0

**MongoDB index names**

The MongoDB indices are named using the first letters of the fields that compose the index. This change allows the automatic management of index creation on DocumentDB. This change requires the execution of a MongoDB script to delete, and then recreate AM indices. For more information about this change, see the [migration guide](https://documentation.gravitee.io/am/v/4.0/getting-started/install-and-upgrade-guides/upgrade-guide).

**Enterprise Edition plugins**

Some plugins are available to only Enterprise Edition and requires a license to use them. For more information about the Enterprise Edition plugins, see the [changelog](https://documentation.gravitee.io/am/v/4.0/releases-and-changelog/changelog/am-4.0.x)

## Breaking changes from 3.X

Here are the breaking changes from versions 3.X of Gravitee.

### 3.21.6, 3.20.11, and 3.19.17

**Rename or Remove users with duplicate user name**

In the **users** collection/table in AM version 3.21.6 / 3.20.11 / 3.19.17, there is a unique constraint on the `username` field. This constraint fixes the [AM-680](https://github.com/gravitee-io/issues/issues/9117) bug to avoid users with the same user name within an identity provider (IDP). Users with same user name are not active users, and it is not possible to log in using these user’s details. As a result, you may experience issues while upgrading Access Management (AM) from any previous version to 3.21.6 in case the **users** collection/table already has more than one user with the same user name in the `username` field. For the relational database, there could be a unique constraint error in the management API log and for the MongoDB ,the application may not start as MongoDB does not apply the unique constraint due to duplicate data. To start the application, you need to rename or delete the duplicate users from both the **users** collection/table and the corresponding identity provider collection/table.

To delete the duplicate users, complete the following steps :

1. Run a query to find all the users with the duplicate user name from the **users** collection/table.
2. Rename or Delete these users from the corresponding identity provider collection/table.
3. Rename or Delete these users from the users collection/table.

**MongoDB**

{% hint style="danger" %}
Complete these steps in a test environment first.
{% endhint %}

The mostly used profile is considered as the reference and other will be renamed with a "\_TO\_RENAME\_OR\_DELETE" suffix.

For safety, this script define at the beginning a boolean **dryRun** set to **true** to only display the script output and see the action that is applied in case of duplicate.

We strongly recommend executing this script in a test environment first. Backup the database before executing in the production environment.

{% hint style="info" %}
Whatever the dryRun value is, this script generates a summary in JSON format about actions that have been applied. If there are some errors entries, you have to check into the database and manually manage these cases.
{% endhint %}

```bash
 $>mongosh mongohostname:27017/gravitee-am /tmp/username_uniqueness.js | tee /tmp/script.out
```

**Relational Database**

{% hint style="danger" %}
Complete these steps in a test environment first.
{% endhint %}

To help you, A liquibase script is executed. This script identifies duplicates and rename some of them according to the connection metadata for each profile. The mostly used profile is considered as the reference and other is renamed with a "\_TO\_RENAME\_OR\_DELETE" suffix.

We strongly recommend executing upgrade in a test environment first. Backup the database before executing in the production environment.

If the Management API startup fails, check the logs and see if some duplicates are on error. If there aere errors, for these specific usernames, you will to manually rename them.

If a username cannot be duplicate, there is an error into the logs referencing the username and the identity provider.

{% hint style="info" %}
* In case of liquibase script error, the management API may fail to start and the **databasechangeloglock** has the `locked` column set to true. Once the duplicate is managed manually, the `locked` columns have to be updated to false to make the liquibase execution possible. You can update the lock using this query : `UPDATE DATABASECHANGELOGLOCK SET LOCKED=0`
* After the migration, make sure that the **idp\_users\_xxx** tables contains a unique index in the username column. If there is no index, create this index.
{% endhint %}

Here are two types of User entry errors:

```bash
Username 'duplicateuser' can't be processed due to unknown identity provider with id 'idpinternal'
Duplicate user detected in IdentityProvider different from the default one for username 'duplicateuser' and idp 'idpinternal'
```

Organization User entry example:

```bash
Organization Username 'duplicateuser' migration only manages gravitee & cockpit identity providers
```

Run the following **select** statement to identify all data with duplicate user name before the upgrade.

```bash
-- on USERS table
select id, u.username, u.source
from users u,
(select username, source
from (select username, source, count(username) as count
from users
group by source, username) as multiEntries
where multiEntries.count > 1) aa
where u.username = aa.username
and u.source = aa.source

-- on ORGANIZATION_USERS table
select id, u.username, u.source
from organization_users u,
(select username, source
from (select username, source, count(username) as count
from organization_users
group by source, username) as multiEntries
where multiEntries.count > 1) aa
where u.username = aa.username
and u.source = aa.source
```

**Manual actions in case of errors**

_Rename duplicate for users table_

1. Select the username on error.

```bash
select id, external_id, username, source, logins_count, logget_at, created_at from users where username = 'duplicateuser' and source = 'idpinternal';
"id"	"external_id"  "username"  "source"  "logins_count"  "logget_at"  "created_at"
"xxxxxxxx-eeee-aaaa-bc0b-7bef9bec6af4" "xxxxxxxx-ef9b-4c6a-bc0b-7bef9bec6af4"	"duplicateuser"  "idpinternal" '1' '2023-10-11 13:18:21.555' '2023-10-11 13:18:20.555'
"yyyyyyyy-bbbb-cccc-bc0b-7bef9bec6af4" "yyyyyyyy-ef9b-4c6a-bc0b-7bef9bec6af4"	"duplicateuser"  "idpinternal" '0' '2023-10-11 13:18:20.555' '2023-10-11 13:18:20.555'
```

Second search for the identity provider linked to the user.

```bash
select id, type, name, configuration from identities where id = 'idpinternal';
```

3. Based on the identity provider type, the action maybe different. In this procedure, we are considering an JDBC IDP. Check the configuration field's connection settings to the IDP database, the table, and the table column containing the entry id, external ID of the user table, and the table column containing the username.

```bash
select id, username from idp_table where username = 'duplicateuser';
"id"	"username"
"xxxxxxxx-ef9b-4c6a-bc0b-7bef9bec6af4"	"duplicateuser"
"yyyyyyyy-ef9b-4c6a-bc0b-7bef9bec6af4"	"duplicateuser"
```

4. Based on the users table query output, choose the one that you want to preserve, and then rename to order into the the users table and into the idp table. Ensure that the user you are updating the exrernal\_id in the users table matching the user id into the idp table.

**Rename duplicate from Organization users Table**

The procedure is the same as the one for the **users** table but need to be applied on the **organization\_users** table.

### 3.21

**Docker Images**

To be compliant with CIS\_Docker\_v1.3.1\_L1, the docker images use the `graviteeio` user. This change means that if you use the official images and deploy them on your k8s installation, nothing changes. If you build your own Dockerfile from Gravitee images, you must provide the correct rights according to your modifications. If you deploy on `openshift`, you have to add the following configuration:

```bash
securityContext:
    runAsGroup: 1000
```

**RxJava 3 and Plugins**

The introduction of RxJava3 lead to upgrades on plugins that were both dependent on this library directly or through Access Management libraries:

* [gravitee-am-factor-otp-sender - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/factors/gravitee-am-factor-otp-sender/)
* [gravitee-am-factor-fido2 - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/factors/gravitee-am-factor-fido2/)
* [gravitee-am-factor-http - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/factors/gravitee-am-factor-http/)
* [gravitee-am-identityprovider-kerberos - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-kerberos/)
* [gravitee-am-identityprovider-cas - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-cas/)
* [gravitee-am-identityprovider-http-flow - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-http-flow/)
* [gravitee-am-identityprovider-saml - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-saml2-generic/)
* [gravitee-am-gateway-handler-saml2-idp - 2.0.0](https://download.gravitee.io/#pre-releases/graviteeio-ee/am/plugins/gateway/handlers/gravitee-am-gateway-handler-saml2-idp/)
* [gravitee-service-geoip - 2.0.0](https://download.gravitee.io/#plugins/services/gravitee-service-geoip/)
* [gravitee-risk-assessment - 2.0.0](https://download.gravitee.io/#graviteeio-ee/plugins/services/risk-assessment/gravitee-risk-assessment-core/)

Some of the plugins are still in alpha. They will soon be released after Access Management 3.21.x.

### 3.20

**Improved security on default installations of Access Management**

With this update, the following are enabled to improve security:

* CSP directives
* X-XSS-Protection header
* X-Frame-Options header

Analyze your deployment needs to adapt the default values that we put in place.

### 3.19

**Theme and Branding**

With this update, there is a [**theme builder**](https://docs.gravitee.io/am/current/am_userguide_branding_theme_builder.html)**,** which enables Access Management (AM) users to create unique AM templates. The theme builder has new assets that are used by the default forms and emails of AM. All the assets provided before AM 3.19 are still served by the Gateway to render the old form templates. Those assets are deprecated and will be removed in a future version. Here is a list of deprecated assets:

* css/access\_confirmation.css
* css/forgot\_password.css
* css/login.css
* css/mfa\_challenge\_alternatives.css
* css/mfa\_challenge.css
* css/mfa\_enroll.css
* css/mfa\_recover\_code.css
* css/password\_validation.css
* css/register.css
* css/registration\_confirmation.css
* css/reset\_password.css
* css/webauthn\_login.css
* css/webauthn\_register.css
* js/password-validation.js

**Mitigate Cross Site Scripting (XSS) and Cross Site Framing**

{% hint style="danger" %}
By default in AM 3.20, to improve security on default installations of AccessManagement, CSP directives, X-XSS-Protection header, and X-Frame-Options header are enabled. Analyze your deployment needs to adapt the default values that we put in place.
{% endhint %}

Gateway CSP:

```
csp:
    script-inline-nonce: true
    directives:
      - "default-src 'self';"
      - "script-src 'self' https://cdn.jsdelivr.net/npm/@fingerprintjs/fingerprintjs@3/dist/fp.min.js https://cdn.jsdelivr.net/npm/@fingerprintjs/fingerprintjs-pro@3/dist/fp.min.js *.gstatic.com *.google.com;"
      - "img-src 'self' data: 'unsafe-inline';"
      - "style-src 'self' 'unsafe-inline';"
      - "frame-ancestors 'none';"
      - "frame-src 'self' https://www.google.com;"
```

Gateway XSS-Protection:

```
 xss:
    action: 1; mode=block
```

Gateway X-Frame-Option:

```
 xframe:
    action: DENY
```

### 3.18

**Bundle Community Edition and Enterprise Edition**

{% hint style="warning" %}
Access Management versions from 3.17.2 to 3.17.4 haven been impacted by a regression introduced in the 3.17.2 version of AM. We strongly advise you to upgrade directly to the 3.17.5 or 3.18.4 minimum. For more details about this change, see [Upgrade to 3.18](https://docs.gravitee.io/am/current/am_installguide_migration.html#upgrade_to_3_17_2_3_17_3_3_17_4_3_18_0_3_18_1_3_18_2_3_18_3).
{% endhint %}

With this update, Gravitee provides a single bundle for the Access Management (AM) Community Edition (CE) and Enterprise Edition (EE). By default, this bundle or docker image provide CE features and they do not contain EE plugins. If you want to start AM EE with plugins that you paid for, you have to deploy the license key and EE plugin that you need.

_Start AM EE with Docker_

If you use docker to start AM, after a docker-compose, you find a snippet that mounts two volumes to complete the following actions:

* To deploy enterprise plugins in an additional plugin directory.
* To deploy the license file.

```
management:
    image: graviteeio/am-management-api:3.18.0
    container_name: gio_am_management
    volumes:
      - /path/to/plugins-dir:/opt/graviteeio-am-management-api/plugins-ee
      - /path/to/license-dir/license.key:/opt/graviteeio-am-management-api/license/license.key
    environment:
      - GRAVITEE_PLUGINS_PATH_0=/opt/graviteeio-am-management-api/plugins
      - GRAVITEE_PLUGINS_PATH_1=/opt/graviteeio-am-management-api/plugins-ee

  gateway:
    image: graviteeio/am-gateway:3.18.0
    container_name: gio_am_gateway
    restart: always
    volumes:
      - /path/to/plugins-dir:/opt/graviteeio-am-gateway/plugins-ee
      - /path/to/license/license.key:/opt/graviteeio-am-gateway/license/license.key
    environment:
      - GRAVITEE_PLUGINS_PATH_0=/opt/graviteeio-am-gateway/plugins
      - GRAVITEE_PLUGINS_PATH_1=/opt/graviteeio-am-gateway/plugins-ee
```

_Deploy AM EE with Helm_

If you use helm, you have to mount the license file using a secret, and then in the `additionalPlugins` section for the gateway and the api, specify which EE plugin to download.

```
gateway:
  additionalPlugins:
  - https://download.gravitee.io/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-saml2-generic/gravitee-am-identityprovider-saml2-generic-<version>.zip
  extraVolumeMounts: |
    - name: graviteeio-license
      mountPath: /opt/graviteeio-am-gateway/license
      readOnly: true
  extraVolumes: |
    - name: graviteeio-license
      secret:
        secretName: graviteeio-license

api:
  additionalPlugins:
  - https://download.gravitee.io/graviteeio-ee/am/plugins/idps/gravitee-am-identityprovider-saml2-generic/gravitee-am-identityprovider-saml2-generic-<version>.zip
  extraVolumeMounts: |
    - name: graviteeio-license
      mountPath: /opt/graviteeio-am-management-api/license
      readOnly: true
  extraVolumes: |
    - name: graviteeio-license
      secret:
        secretName: graviteeio-license
```

**WebAuthn (passwordless) V2 JavaScript files**

To better match the recommendation asked by Apple to use biometric devices for WebAuthn (passwordless) feature, backend APIs and JavaScript scripts have been updated to reflect that change.

If you use webauthn JavaScript scripts in your custom HTML templates, we strongly advise you to use the v2 version started from the 3.18.0 version.

For more information about the recommendation from Apple, go to [WebKit Bugzilla](https://bugs.webkit.org/show_bug.cgi?id=213595).

```bash
WebAuthn Register

--- <script th:src="@{../assets/js/webauthn.auth.js"></script>
--- <script th:src="@{../assets/js/webauthn-register.js}"></script>

+++ <script th:src="@{../assets/js/webauthn.auth-v2.js"></script>
+++ <script th:src="@{../assets/js/webauthn-register-v2.js}"></script>
```

```bash
WebAuthn Login

--- <script th:src="@{../assets/js/webauthn.auth.js"></script>
--- <script th:src="@{../assets/js/webauthn-login.js}"></script>

+++ <script th:src="@{../assets/js/webauthn.auth-v2.js"></script>
+++ <script th:src="@{../assets/js/webauthn-login-v2.js}"></script>
```

**IP, User Agent, and User consent**

The User IP and User-Agent used for audit logs require the user to consent to exploit the information.

* `uc_geoip` : consent for IP and geolocation
* `uc_ua` : consent for User Agent

You can use the following code:

```bash
 <input class="mdl-checkbox__input" type="checkbox" th:checked="${uc_geoip}" id="uc_geoip" name="uc_geoip">
    <input class="mdl-checkbox__input" type="checkbox" th:checked="${uc_ua}" id="uc_ua" name="uc_ua">
```

If the use have consented to these, you can simply add those inputs as `hidden` form fields. Here is an example:

```bash
 <input class="mdl-checkbox__input" type="hidden" th:value="on"  id="uc_geoip" name="uc_geoip">
    <input class="mdl-checkbox__input" type="hidden" th:value="on"  id="uc_ua" name="uc_ua">
```

For more information about this change, see [Risk-based MFA](https://docs.gravitee.io/am/current/am_userguide_mfa_risk_based.html#user_activity_and_consent).

{% hint style="info" %}
From **3.18.6**, you can implicit user consent in **gravitee.yml** file on the gateway side. In the **consent** section of the yml file, variable **ip** and **user-agent** is introduced for collecting user consent implicitly.
{% endhint %}

### 3.17.2

{% hint style="warning" %}
Access Management versions from 3.17.2 to 3.17.4 haven been impacted by a regression introduced in the 3.17.2 version of AM. We strongly advise you to upgrade directly to the 3.17.5 or 3.18.4 minimum. For more details about this change, see [Upgrade to 3.18](https://docs.gravitee.io/am/current/am_installguide_migration.html#upgrade_to_3_17_2_3_17_3_3_17_4_3_18_0_3_18_1_3_18_2_3_18_3).
{% endhint %}

**Automatic redirection to External IDP**

Access Management 3.17.0 introduced the selection rules on application identity providers. These rules are used in accordance with the identifier-first login feature to redirect to the identity provider based on the defined rule and the user input.

With this update, the rules on external identity providers are evaluated also during the get login page to redirect quickly to the relevant provider and save a user interaction.

### 3.17

**Allowed domain lists**

Due to the selection rule feature added in application identity providers, domain whitelists now operate after login and not after identifier-first login. For more information about this change, see[Identifier-first Login Flow](https://docs.gravitee.io/am/current/am_userguide_login_identifier_first_login_flow.html)

**Application Identity Providers**

At application level, identity providers support the following actions:

* Priority: When the end user tries to log in, the application will first try to log in with the highest priority identity provider.
* Selection rule: When the end user tries to log in, the application will try to log in with the identity provider that matches the rule.

For more information about this change, see [Application Identity Providers](https://docs.gravitee.io/am/current/am_userguide_client_identity_providers.html).

Also, at management-api level, the schema changes to save the new application configuration:

* Prior to this update:

```
{
    ...
    "identities": [
      "idp-id-1", "idp-id-2", "idp-id-3"
    ],
    ...
}
```

* After this update:

```
{
    ...
    "identityProviders":[
      { "identity" : "idp-id-1", "selectionRule" : "", "priority": 0 },
      { "identity" : "idp-id-2", "selectionRule": "{#request.params['username'] matches '.+gravitee.+'}", "priority":1 },
      { "identity" : "idp-id-3", "selectionRule": "", "priority":2 }
  ],
    ...
}
```

Finally, you can check the API reference. To check the APU reference, go to [Management API reference](https://docs.gravitee.io/am/current/am_devguide_management_api_documentation.html).

### 3.15

**OAuth2/OpenID**

Prior to this update, If a user consented to the `openid` scope and no requested claim was provided, the `full_profile` scope was implicit. Otherwise only the requested claims were provided

With this update, you have to explicitly request the `full_profile` scope claim to get the entire user profile information.

**Identity Provider / RoleMappers**

RoleMappers attached to an identity provider allow the attribution of a role dynamically based on a matching rule.

Prior to this update, these dynamic roles were stored in the same location as the manually assigned roles, and we could not determine whether a Role was attributed using RoleMapper or manually using the portal.

With this update, we introduced `dynamic roles`, which are separated from the manually assigned roles.

{% hint style="warning" %}
As we cannot differentiate between the two types of roles before 3.15 and how those roles were assigned, we cannot automate the migration of roles.
{% endhint %}

### 3.12

**Management REST API: Application Scopes**

Pior to this update, the application OAuth settings contained multiple collections about scopes. Here are the collections about scopes:

* scopes: A list with all scopes authorized for the application.
* defaultScopes: A list of scopes added as default if the authorized request doesn’t specify a list of scopes.
* scopeApprovals: A map to specify the amount of time (in seconds) that a scope is considered acceptable by the end user.

```bash
{
  "settings": {
    "oauth": {
      "scopes": [ "scope1", "openid"],
      "defaultScopes": [ "openid"],
      "scopeApprovals": { "opendid" : 3600}
    }
  }
}
```

More settings are related to a scope, the OAuth settings for an application have to be refactored to provide a single list, `scopeSettings`, containing objects with scope settings. **This object has the following attributes**:

* **scope**: the scope name.
* **defautlScope**: boolean to defined this scope as a default one if the authorize request doesn’t specify a list of scopes.
* **scopeApproval**: the amount of time (in seconds) that a scope is considered as accepted per the end user.

### 3.10.6

**Extension Grants**

Before v3.10.6, claims mapping for the extension grant worked only if you had user existence checks off. Starting from v3.10.6, this behavior has changed. If you use the extension grant with claims mapping and user existence enabled, you need to validate the content of generated tokens.

### 3.10.4

**JWK**

The `use` attribute is defined for JWK exposed through the `jwks_uri` endpoint. For more information, go to the [Datatracker](https://datatracker.ietf.org/doc/html/rfc7517#section-4.2)

You can define this value when you configure the domain certificates ( **Settings > domains > mydomain > certiciates**.).

{% hint style="warning" %}
If one of your certificate is currently used to decrypt/encrypt a JWT, update your certificates configurations .
{% endhint %}
