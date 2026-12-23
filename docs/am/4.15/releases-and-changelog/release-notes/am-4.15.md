---
description: Release notes for Gravitee Access Management 4.15.
---

# AM 4.15

## Breaking Changes

Check these changes before you upgrade to AM 4.15. For the required actions, see [Breaking Changes for Access Management](../../getting-started/install-and-upgrade-guides/breaking-changes-for-access-management.md).

#### **Client URI fetching blocks non-public addresses**

* The AM Gateway no longer fetches `jwks_uri`, `request_uri`, or `sector_identifier_uri` documents that resolve to non-public addresses, such as loopback, private, and link-local addresses. It doesn't follow redirects for these requests.
* If your clients use internal URLs, set `security.oidc.http.client.allowPrivateIpAddress` to `true` in `gravitee.yml`. For `jwks_uri`, you can instead configure the client's keys inline as a JSON Web Key Set (JWKS). See [Configure client URI fetching](../../getting-started/configuration/configure-am-gateway/README.md#configure-client-uri-fetching).

#### **Certificate-based authentication needs a trusted callback host and a CSRF token**

* AM 4.15 ships version 3.0.0 of the certificate-based authentication (CBA) plugin.
* The AM Gateway accepts the CBA login callback only when the callback host is a domain virtual host, or a host listed in the new gateway setting `auth.cba.trustedCallbackHosts`.
* A custom `cba_login` template must include the CSRF token field. The default template already contains it. See [Certificate Based Authentication](../../guides/login/certificate-based-authentication.md#gateway-settings).

#### **`jwt.secret` must be a strong secret**

* The Management API and the AM Gateway refuse to start when `jwt.secret` is missing, is the former default value, or is shorter than 32 bytes.
* The distribution and the Helm chart no longer ship a value for `jwt.secret`, and the Docker Compose file requires the `GRAVITEE_JWT_SECRET` environment variable.
* When you change the value, users must log in again, and tokens that the default certificate signed become invalid. See [Configure a Production-ready AM Environment](../../getting-started/install-and-upgrade-guides/configure-a-production-ready-am-environment.md).

#### **Access tokens use the `at+jwt` type**

* The AM Gateway signs access tokens with the `typ` header `at+jwt`, as defined in RFC 9068, instead of `JWT`. Access tokens issued before the upgrade keep `JWT`.
* To keep `JWT`, set `handlers.oauth2.accessToken.atJwt.enabled` to `false` in the AM Gateway `gravitee.yml`.

#### **Silent re-authentication accepts only an ID token issued to the requesting application**

* The AM Gateway accepts an `id_token_hint` only when its `aud` claim contains the `client_id` of the request, its `domain` claim names the security domain of the request, and it isn't an `at+jwt` access token.
* If a check fails, AM ignores the hint. The CIBA authentication endpoint applies the same checks. See [Silent re-authentication](../../guides/login/silent-reauthentication.md).

#### **SAML 2.0 identity provider checks more of the SAML response**

* The SAML 2.0 identity provider checks the status, the destination, the recipient, the audience, and the issuer of the SAML response. The maximum date validation tolerance is 300 seconds.
* A reverse proxy in front of the AM Gateway must forward the `X-Forwarded-*` headers. See [Add a SAML 2.0 identity provider](../../guides/identity-providers/enterprise-identity-providers/saml-2.0.md#validation-of-the-saml-response).

#### **The Automation API turns off "Allow applications to grant all tool scopes" when it is missing**

* An Automation API PUT request on a domain that doesn't include `allowAllToolScopes` in the `oidc` block turns the setting off. To keep it on, add `allowAllToolScopes: true` to the `oidc` block.

#### **Groovy policy**

* Scripts that read an object field with `obj["key"]` may fail. To fix this, use `obj.get("key")`.

#### **The default administrator account is disabled by default**

* Starting with AM 4.15, the built-in `admin` user is no longer created at bootstrap. The Management API property `security.defaultAdmin` now defaults to `false`, and fresh installations no longer ship with a well-known `admin` / `adminadmin` login.
* To access the Console after a fresh install, declare at least one administrator with the `ORGANIZATION_OWNER` role in an in-memory identity provider. Use a BCrypt hash (`$2a$` prefix only) for the password. See [Breaking Changes for Access Management](../../getting-started/install-and-upgrade-guides/breaking-changes-for-access-management.md).
* Existing installations that rely on the default `admin` user have nothing to do, because the inline provider still exists.
* The sample `adminadmin` hash in the Helm `values.yaml` is for illustration only. Generate your own password hash, and never keep the sample value in production.

{% code title="gravitee.yml" %}
```yaml
security:
  defaultAdmin: false
  providers:
    - type: memory
      enabled: true
      password-encoding-algo: BCrypt
      users:
        - user:
          username: <your-admin-username>
          firstname: <first name>
          lastname: <last name>
          password: <BCrypt hash>
          role: ORGANIZATION_OWNER
```
{% endcode %}

{% code title="values.yaml" %}
```yaml
api:
  security:
    defaultAdmin: false
    providers:
      - type: memory
        enabled: true
        users:
          - user:
            username: <your-admin-username>
            firstname: <first name>
            lastname: <last name>
            password: <BCrypt hash>
            role: ORGANIZATION_OWNER
```
{% endcode %}

#### **Logout redirects only to registered URIs**

* The `/logout` and `/logout/callback` endpoints redirect to a `post_logout_redirect_uri` or `target_url` only when it matches a registered post logout redirect URI. The URI must be registered on the application or, if the application has none, on the security domain. Otherwise, the AM Gateway returns `invalid_request`.
* Register the URIs under **Post logout redirect URIs** in the application or domain settings. To restore the previous behavior while you do, set `legacy.logout.allowUnregisteredRedirectUri` to `true` in the AM Gateway `gravitee.yml`. See [Redirect users after logout](../../guides/session-management.md#redirect-users-after-logout).

## Improvements

#### **Setting for MCP tool scopes**

* The new domain setting **Allow applications to grant all tool scopes** controls how the AM Gateway grants MCP tool scopes. In the Management API, the field is `oidc.allowAllToolScopes`.
* Upgraded domains get the setting on, and new domains start with it off. Gravitee recommends that you turn it off. See [MCP Servers](../../guides/mcp-servers/README.md#tool-scope-handling).
