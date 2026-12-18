---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/getting-started/install-and-upgrade-guides/upgrade-guide
description: Upgrading Access Management 4.14 creates application table indexes automatically. Follow the upgrade steps for your version and deployment.
---
# Upgrade guide

{% hint style="warning" %}
**If your upgrade skips versions:** Read the version-specific upgrade notes for each intermediate version. You may be required to perform manual actions as part of the upgrade.

**Run scripts on the correct database:** `gravitee` is not always the default database. Run `show dbs` to return your database name.
{% endhint %}

## 4.15 Upgrade guide

### Before the upgrade

Read the 4.15.0 section of [Breaking Changes for Access Management](breaking-changes-for-access-management.md).

If you use Groovy scripts, scripts that read an object field with `obj["key"]` may fail. To fix this, use `obj.get("key")`.

Maps are not impacted.

Check that your resource servers accept access tokens with the `at+jwt` type. To keep the `JWT` type, see [Gateway gravitee.yml](#gateway-gravitee.yml).

If a reverse proxy is in front of the AM Gateway, check that it forwards the `X-Forwarded-*` headers. Without them, SAML 2.0 logins fail.

### Configuration to adapt

#### Management API and Gateway gravitee.yml

Set `jwt.secret`, or the `GRAVITEE_JWT_SECRET` environment variable, to a random value of at least 32 bytes. Use the same value on the Management API and the AM Gateway. The Management API and the AM Gateway refuse to start when the value is missing, is the former default value, or is shorter than 32 bytes.

```bash
openssl rand -hex 32
```

If your installation used the former default value, all user sessions become invalid after the upgrade, and users must log in again.

#### Gateway gravitee.yml

To keep the `JWT` type on access tokens, set `handlers.oauth2.accessToken.atJwt.enabled` to `false`:

```yaml
handlers:
  oauth2:
    accessToken:
      atJwt:
        enabled: false
```

If a domain uses certificate-based authentication (CBA) and has no virtual host, add the host that users use to reach the AM login page to `auth.cba.trustedCallbackHosts`. Without this setting, every CBA login for that domain fails with `Invalid callback URL`. For more information, see [Certificate Based Authentication](../../guides/login/certificate-based-authentication.md#gateway-settings).

```yaml
auth:
  cba:
    trustedCallbackHosts: auth.example.com
```

#### Custom templates

If you customized the `cba_login` template on a domain, on an application, or in a theme, add the CSRF token field inside the form. Without this field, the gateway rejects the CBA login.

```html
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
```

#### Helm

Set `api.jwt.secret` and `gateway.jwt.secret` to the same random value of at least 32 bytes. If the values are empty, the chart leaves `jwt.secret` out of `gravitee.yml`, so you can set `GRAVITEE_JWT_SECRET` from an environment variable or a secret instead.

### After the upgrade

On the **MCP Servers** page of each domain, check the **Allow applications to grant all tool scopes** setting. The upgrade turns it on for existing domains. Gravitee recommends that you turn it off. For more information, see [MCP Servers](../../guides/mcp-servers/README.md#tool-scope-handling).

## 4.13 Upgrade guide

### Before the upgrade

Find applications that define their own password policy if any. This feature is removed 4.13. Recreate them as domain or identity-provider password policies to make sure that a password policy will be applied.

Custom plugins that use `AuthenticationFlowContextService` or `ExtensionGrantProvider` need to be adapted and rebuilt. `AuthenticationFlowContextService` moved from `io.gravitee.am.service.AuthenticationFlowContextService` to `io.gravitee.am.gateway.handler.common.service.AuthenticationFlowContextService`. The `io.gravitee.am.extensiongrant.api.ExtensionGrantProvider` interface has evolved.

### Configuration to adapt

#### Management API gravitee.yml

Remove the `repositories.gateway`, `repositories.oauth2` and `ratelimit` blocks. The Management API now handles only the management scope.
Set `console.ui.url` correctly, the Console now uses it as the redirect after login, instead of a hard-coded `localhost:4200`.

`domains.identities.default.useSystemCluster` (default true): behaviour change. A new domain’s default identity provider is now bound to the system cluster instead of copying the management MongoDB URI. Set it to false to keep the 4.12 behaviour. Existing identity providers are not affected.

`repositories.system-cluster-restricted (default false)`: prevent an admin to define database and collection name when "use system cluster" option is used in MongoDB IDP.

#### Gateway gravitee.yaml:

Liquibase has to be enabled if you are using RDMS. `repositories.<scope>.jdbc.liquibase.enabled` turns Liquibase on or off per scope, overriding the global `liquibase.enabled`.

#### Helm

`console.ui.url` and `console.api.url` are now always written. When left empty they are built as `https://<first ingress host><path>`. Set them explicitly if you use plain http or the first host is not the right one.

On JDBC, Gateway has to run the `oauth2` and `gateway` database migrations. Make sure Liquibase is active.

### Upgrade Order

{% hint style="warning" %}
Before upgrading, create a backup of the database
{% endhint %}

Management API first.

This step:

* applies 13 management schema changes on JDBC. All are additive and can be re-run safely.
* creates the new trusted_domains structures.
* migrates each domain’s inline trusted issuers into trusted domains (DomainTrustedIssuerUpgrader) and moves the SPIFFE settings into keyRetrievalSettings.

Roll the gateways. You don’t need to stop all nodes at once. During the rollout, 4.12 gateways still read the old trust_domains, so trust changes made in 4.13 are invisible to them.

### After the upgrade

Check the Management API logs:

* WARN lines for trusted issuers that were not migrated (name too long or already taken).
* customised consent pages: they still work, but scopes can now be selected one by one; mark scopes required where needed

## 4.12 Upgrade guide

### Application table indexes

In AM 4.12.0 and later, database indexes are created automatically on the JDBC applications table or MongoDB collection during upgrade to support cursor pagination by `updatedAt` and `name` fields. No manual migration steps are required.

## 4.7 Upgrade guide 

For the 4.7 upgrade guide, see [4.7 Upgrade guide](4.7-upgrade-guide.md)

### 4.5 Upgrade guide

### General

Upgrading to AM 4.5 is deployment-specific. The [4.0 breaking changes](https://documentation.gravitee.io/am/v/4.0/releases-and-changelog/changelog/am-4.0.x#gravitee-access-management-4.0.0-july-20-2023) must be noted and/or adopted for a successful upgrade.

### MongoDB indices

Starting with AM 4.0, the MongoDB indices are now named using the first letters of the fields that compose the index. This change will allow automatic management of index creation on DocumentDB.

Before starting the Management API service, please execute the following [script](https://github.com/gravitee-io/gravitee-access-management/blob/master/gravitee-am-repository/gravitee-am-repository-mongodb/src/main/resources/scripts/create-index.js) to delete and recreate indices with the correct convention. If this script is not executed, the service will start, but there will be errors in the logs.
