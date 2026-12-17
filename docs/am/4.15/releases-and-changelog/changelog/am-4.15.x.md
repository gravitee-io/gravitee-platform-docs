---
hidden: false
noIndex: false
description: >-
  This page contains the changelog entries for AM 4.15.0 and any future minor or
  patch AM 4.15.x releases.
---

# AM 4.15.x

## Gravitee Access Management 4.15.0

<details>

<summary>Breaking changes</summary>

* The AM Gateway no longer fetches `jwks_uri`, `request_uri`, or `sector_identifier_uri` documents that resolve to non-public addresses. Set `security.oidc.http.client.allowPrivateIpAddress` to `true` to allow them.
* Certificate-based authentication (CBA) accepts the login callback only when its host is a domain virtual host or is listed in the new gateway setting `auth.cba.trustedCallbackHosts`. A custom `cba_login` template must include the CSRF token field. For the required actions, see [Breaking Changes for Access Management](../../getting-started/install-and-upgrade-guides/breaking-changes-for-access-management.md).
* The Management API and the AM Gateway refuse to start when `jwt.secret` is missing, is the former default value, or is shorter than 32 bytes.
* Access tokens use the `at+jwt` type. Set `handlers.oauth2.accessToken.atJwt.enabled` to `false` to keep `JWT`.
* Silent re-authentication accepts only an ID token issued to the requesting application as `id_token_hint`.
* The SAML 2.0 identity provider checks the status, the destination, the recipient, the audience, and the issuer of the SAML response. The maximum date validation tolerance is 300 seconds.
* An Automation API PUT request that doesn't include `allowAllToolScopes` turns the setting off.

</details>

<details>

<summary>Improvements</summary>

* New domain setting **Allow applications to grant all tool scopes** controls how the AM Gateway grants MCP tool scopes. In the Management API, the field is `oidc.allowAllToolScopes`. Upgraded domains get the setting on, and new domains start with it off. Gravitee recommends that you turn it off. For more information, see [MCP Servers](../../guides/mcp-servers/README.md#tool-scope-handling).

</details>
