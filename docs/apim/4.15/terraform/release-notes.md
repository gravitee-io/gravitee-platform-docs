---
description: Release notes
metaLinks:
  alternates:
    - release-notes.md
---

# Terraform release notes

## 1.3.0

**Terraform Registry:** [gravitee-io/apim](https://registry.terraform.io/providers/gravitee-io/apim/1.3.0)

Version **1.3.0** adds Authorization Management to the Gravitee APIM Terraform provider: PDP gateways, GAPL schemas, entities, and policies, managed as code through the Automation API. It also adds the APIM 4.14 settings of MCP proxies. The provider no longer plans a change after every apply for the defaults APIM saves into plugin configurations, the flags of API properties, and dictionary values APIM reads masked.

### Highlights

- **Four new managed resources** for Authorization Management: `apim_authz_pdp`, `apim_authz_schema`, `apim_authz_entity`, and `apim_authz_policy`. Each resource has a matching data source.
- **New `apim_mcp_proxy` settings:** fine-grained authorization on a studio's tools with `filter_tools_list`, the caller's own credential forwarded to a studio's servers with `PASSTHROUGH` upstream authentication, and `require_subscription` on OAuth2 MCP plans.
- **Plugin defaults no longer plan a change:** APIM saves the default of every plugin field that a JSON configuration leaves out. Plugins include an entrypoint, an endpoint, a policy step, and a resource. The provider now compares only the fields the configuration declares.
- **Encrypted dictionary values hold against masked reads:** from APIM 4.13.3, a read of an `apim_dictionary` returns each encrypted value masked. Terraform keeps the configured values, so an unchanged configuration plans nothing.
- **API property flags plan cleanly:** the `encrypted` and `dynamic` flags of `apim_apiv4` properties no longer show a change after every apply.
- **APIM 4.14 or later** serves the Authorization Management endpoints and the new MCP proxy settings.
- **Two behavior changes, no schema break:** no attribute is removed or renamed, but two omitted values now behave differently: see [Breaking changes](#breaking-changes).

### New resources

| Resource | Description | Reference (Terraform Registry) |
| --- | --- | --- |
| `apim_authz_pdp` | A PDP gateway: the engine of a `target_pdp_id`, run on the gateway nodes of a sharding `tag`, with an optional AuthZEN endpoint. It reports the `routing_scope` that the other resources target | [apim_authz_pdp](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/authz_pdp) |
| `apim_authz_schema` | The GAPL schema a PDP gateway checks policies and entities against. One schema per PDP gateway | [apim_authz_schema](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/authz_schema) |
| `apim_authz_entity` | A principal or a resource that policies name, with its attributes and parents, published to the PDP gateways it targets | [apim_authz_entity](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/authz_entity) |
| `apim_authz_policy` | A GAPL policy of `permit` and `forbid` statements, deployed to the PDP gateways it targets | [apim_authz_policy](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/authz_policy) |

Guide: [Authorization as code](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_authorization). Repository mirror: `examples/use-cases/authorization/`.

The Authorization Management resources need APIM 4.14 with the Authorization Management module, and a license that includes it.

APIM refuses to delete a PDP gateway that is the only target of an entity or a policy, and deletes nothing: retarget them, or destroy them in the same run. When you delete an entity, APIM deletes the `RESOURCE` entities that have it as a parent, and detaches the `PRINCIPAL` ones. APIM refuses a delete that would remove or detach more entities than its cascade limit.

### New and changed fields (by resource)

#### `apim_authz_pdp` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name` | string | `hrid` requires replacement when changed |
| `target_pdp_id`, `tag` | string | The engine and the gateway nodes that run it. Both are fixed at creation: another value is refused at plan time |
| `strict` | bool | Whether the engine checks policies and entities against its schema. Default `false`. Shared by every PDP gateway of one `target_pdp_id`: a change on one PDP gateway changes them all |
| `endpoint.path` | string | Context path of the AuthZEN endpoint. `well_known_path` reports its discovery path |
| `routing_scope` | string | Read-only. `target_pdp_id@tag`, or `target_pdp_id` when untagged. Reference it from `target` and `targets` so Terraform creates the PDP gateway first |
| `environment_id`, `organization_id`, `id` | string | `id` computed |

#### `apim_authz_schema` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name` | string | `hrid` requires replacement when changed |
| `schema` | string | The GAPL schema text, replaced whole on every apply |
| `target` | string | The routing scope of the PDP gateway, or `default`. A `target` another schema holds is refused. Without a `target`, the schema is stored and enforced nowhere |

#### `apim_authz_entity` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid` | string | Requires replacement when changed |
| `kind` | string | `PRINCIPAL` or `RESOURCE`. Fixed at creation |
| `entity_type`, `entity_id` | string | The entity as policies name it, such as `Group` and `travel-agents`. Fixed at creation |
| `attributes` | string (JSON) | Replaced whole on every apply |
| `parents` | list(object) | The entities this one is a member of, each with `entity_type` and `entity_id`. Replaced whole on every apply |
| `targets` | list(string) | The PDP gateways the entity is published to, by routing scope, `default`, or `*` for every PDP gateway. Default `[]`: the default engine on every gateway |
| `active` | bool | Whether the entity is published. Default `true` |

#### `apim_authz_policy` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name` | string | `hrid` requires replacement when changed |
| `entity_id` | string | ID of the policy in the engine and in the Console, starting with `policy.`. Fixed at creation |
| `policy_type` | string | `MCP`, `AGENT`, `MODEL`, `API`, or `CUSTOM`. Fixed at creation |
| `policy_text` | string | The GAPL text, replaced whole on every apply |
| `targets` | list(string) | The PDP gateways the policy is deployed to, by routing scope, `default`, or `*` for every PDP gateway. Default `[]`: the default engine on every gateway. An MCP proxy asks the default engine only |
| `policy_status` | string | Read-only. `DEPLOYED` after every apply, `DISABLED` once the policy is disabled in the Console, until the next apply |

#### `apim_mcp_proxy` / `apim_mcp_proxy` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `studio.filter_tools_list` | bool | Runs the tools list filter on `tools/list`, so each caller sees only the tools they can call. Needs `studio.enable_fga`. When omitted, APIM decides: APIM 4.13 doesn't receive it |
| `studio.upstream_auth.auth.passthrough` | object | Forwards the caller's own credential to the studio's server. A `PROXY` refuses it |
| `plans.security.oauth2.require_subscription` | bool | Accepts only tokens of clients that hold an accepted subscription to the plan. Changes in place on the published plan. When omitted, APIM decides: APIM 4.13 doesn't receive it |
| `tools` | list(object) | Read-only. For a `STUDIO`, the tools it exposes, with the `auth_policy_ref` that an authorization policy names each tool by |

#### `apim_catalog_mcp_server` / `apim_catalog_mcp_server` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `auth_policy_ref`, `tools.auth_policy_ref` | string | Read-only. What an authorization policy names the server and each of its tools by, such as `MCPServer::"github"` |

#### `apim_apiv4`, `apim_shared_policy_group`, `apim_mcp_proxy`, and `apim_subscription`

| Attribute path | Type | Notes |
| --- | --- | --- |
| JSON configurations: endpoints, endpoint groups, entrypoints, page sources, plan security, resources, services, policy steps, and subscription entrypoint configurations | string (JSON) | Fields the configuration leaves out are no longer compared, so the defaults APIM saves never show as a change. A declared field is fully compared. If you remove a field, the plan shows nothing: APIM keeps the last value until the configuration sets it again. With APIM 4.14, a WebSocket entrypoint that leaves out `frameType` no longer plans a change after every apply. For more information, see [Breaking changes and deprecations](../release-information/breaking-changes-and-deprecations.md#websocket-entrypoint-set-the-frame-type-in-terraform-configurations) |

#### `apim_apiv4`

| Attribute path | Type | Notes |
| --- | --- | --- |
| `properties.encrypted` | bool | Read-only. No longer shows as known after apply on every plan |
| `properties.dynamic` | bool | Default `false`. A refreshed plan no longer shows `dynamic = false -> null`, and a property inserted ahead of another no longer takes its flag |
| `properties.encryptable` | bool | Known limitation, unchanged: APIM returns an encryptable property's value encrypted, so it differs from the configured value, and the property plans a change to `value` after every apply |
| `description` of a policy step in `flows` and `plans.flows` | string | Can be up to 4000 characters, instead of 256. APIM versions that still limit it to 256 refuse a longer one on apply |

#### `apim_dictionary` / `apim_dictionary` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `manual.encrypted_properties` | map(object) | No longer write-only. From APIM 4.13.3, the read lists the secret keys APIM holds, with their values masked, and Terraform keeps the configured values. A secret added outside Terraform plans its removal, and one deleted outside Terraform plans its restore. A value changed outside Terraform is still not detected. The data source lists the secret keys, with their values hidden |
| `manual.encrypted_properties.value` | string | An empty value is refused at plan time |
| `dynamic.encryption` | object | When omitted, encrypt-on-fetch is turned off from the first apply. See [Breaking changes](#breaking-changes) |

Guide: [Dictionary Encryption](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_dictionary-encryption).

### Upgrade

```hcl
terraform {
  required_providers {
    apim = {
      source  = "gravitee-io/apim"
      version = "~> 1.3.0"
    }
  }
}
```

Then run:

```bash
terraform init -upgrade
terraform plan
```

### Compatibility

| Provider version | APIM version | Capability |
| --- | --- | --- |
| **1.3.x** | 4.14.x | **Full**: supports the Authorization Management resources and the new MCP proxy settings. The Authorization Management and MCP resources need a license that includes them. Existing configurations continue to work |
| **1.3.x** | 4.13.x | **Compatible**: supports everything in 1.2.x, including the New Developer Portal resources, and dictionary encryption from APIM 4.13.2. APIM 4.13.3 or later is recommended: it reads secrets back masked, so an unchanged configuration plans nothing. APIM 4.13 doesn't serve the Authorization Management resources, `PASSTHROUGH` upstream authentication, `filter_tools_list`, or `require_subscription` |
| **1.3.x** | 4.10.x to 4.12.x | **Compatible**: existing configurations continue to work. These APIM versions don't serve the MCP resources, the new group settings, the New Developer Portal resources, dictionary encryption, or the Authorization Management resources |

### Breaking changes

No resource schema attributes are removed or renamed. The following omitted values now behave differently:

- **`dynamic.encryption` on `apim_dictionary`:** in 1.2.x, omitting it kept the current setting. In 1.3.0, omitting it turns encrypt-on-fetch off from the first apply. Values already encrypted stay encrypted. To keep encrypting fetched values, set `encryption = { encrypt_on_fetch = true }`.
- **Fields removed from a JSON configuration:** removing a field from the JSON `configuration` of a plugin no longer resets it in APIM. Plugins include an entrypoint, an endpoint, and a policy step. The plan ignores fields the configuration leaves out. To change such a field, set its new value explicitly.

## 1.2.0

**Terraform Registry:** [gravitee-io/apim](https://registry.terraform.io/providers/gravitee-io/apim/1.2.0)

Version **1.2.0** adds the New Developer Portal to the Gravitee APIM Terraform provider: the portal and its navigation, the APIs it lists, its documentation pages and homepage, its links, and its themes, managed as code through the Automation API. It also adds the APIM 4.13 settings of v4 APIs: analytics path mappings, request validation, Private Network Access for CORS, native Kafka connection events, and tracing redaction. Dictionaries can also hold encrypted values.

### Highlights

- **Seven new managed resources** for the New Developer Portal: `apim_portal`, `apim_portal_listing`, `apim_documentation_portal`, `apim_documentation_api`, `apim_portal_link`, `apim_api_link`, and `apim_portal_theme`. Each resource has a matching data source.
- **`portal_navigation` on `apim_apiv4`:** the API's own documentation folder tree in the New Developer Portal, with the visibility of each folder.
- **Visibility as code:** `visibility` (`PUBLIC` or `PRIVATE`) on navigation entries, listing entries, documentation pages, and links. When omitted, APIM resolves it from the parent item on every apply: a documentation page or a link made private in the Console becomes public again on the next `terraform apply` that updates it, when its folder is public. Set `visibility = "PRIVATE"` on every item that stays private. For more information, see [Breaking changes and deprecations](../release-information/breaking-changes-and-deprecations.md).
- **New `apim_apiv4` settings:** `listeners.http.path_mappings`, `listeners.http.request_validation`, `listeners.http.cors.allow_private_network`, `analytics.connection_events`, and `analytics.tracing.redaction`.
- **Encrypted dictionary values:** `manual.encrypted_properties` on `apim_dictionary` holds secret properties, and `dynamic.encryption.encrypt_on_fetch` encrypts every value a dynamic dictionary fetches.
- **APIM 4.13 or later** serves the endpoints and fields these resources and settings use.
- **No breaking changes:** no attribute is removed or renamed.

### New resources

| Resource | Description | Reference (Terraform Registry) |
| --- | --- | --- |
| `apim_portal` | A New Developer Portal of the environment, with its top navigation bar under `structure.top_navbar` and the theme it uses in `active_theme_hrid` | [apim_portal](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/portal) |
| `apim_portal_listing` | APIs published at locations of the portal navigation, each with an order and a visibility | [apim_portal_listing](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/portal_listing) |
| `apim_documentation_portal` | A Gravitee Markdown, OpenAPI, or AsyncAPI page of the portal, placed in the top navigation bar or set as the homepage with `area` | [apim_documentation_portal](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/documentation_portal) |
| `apim_documentation_api` | A documentation page of an API, placed in the API's own navigation tree | [apim_documentation_api](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/documentation_api) |
| `apim_portal_link` | A link to a URL in the portal navigation | [apim_portal_link](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/portal_link) |
| `apim_api_link` | A link to a URL in the documentation of an API | [apim_api_link](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/api_link) |
| `apim_portal_theme` | The colors, font, custom CSS, logo, favicon, and background image of the portal, selected on the portal with `active_theme_hrid` | [apim_portal_theme](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/portal_theme) |

Guides: [End-to-end Next-gen Portal](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_portal-next-gen) · [API Internal Portal Navigation](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_v4api-portal-navigation)

Repository mirrors: `examples/use-cases/portal-next-gen/`, `examples/use-cases/v4api-portal-navigation/`.

For how APIM applies each of these objects, see [Portal automation](../developer-portal/new-developer-portal/customize-the-navigation/portal-automation/README.md).

### New and changed fields (by resource)

#### `apim_apiv4` / `apim_apiv4` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `portal_navigation` | list(object) | The API's documentation folder tree in the New Developer Portal, in list order. A folder that isn't listed is created when a listed path needs it |
| `portal_navigation.path` | string | Slash-separated path. Required on each entry |
| `portal_navigation.display_name` | string | Label of the folder |
| `portal_navigation.order` | number | Display order among siblings |
| `portal_navigation.visibility` | string | `PUBLIC` or `PRIVATE`. When omitted, APIM resolves it from the parent folder |
| `listeners.http.path_mappings` | list(string) | Path patterns that group analytics by API path. Removing the attribute keeps the current value: set `path_mappings = []` to clear it |
| `listeners.http.request_validation.reject_null_byte` | bool | Rejects requests whose path or query contains a null byte. Default `false`. Removing the block keeps the current value: set `reject_null_byte = false` to turn it off |
| `listeners.http.cors.allow_private_network` | bool | Allows Private Network Access requests during the CORS preflight (`Access-Control-Allow-Private-Network`). Default `false` |
| `analytics.connection_events` | list(string) | Native Kafka APIs only. The connection events the Gateway reports, among `CONNECTED`, `DISCONNECTED`, and `ERROR`. When absent or empty, the Gateway reports `CONNECTED` and `ERROR` |
| `analytics.tracing.redaction` | object | Masking applied to span attributes before traces are exported: `default_replacement`, and `rules`, each with `attribute_name_pattern`, an optional `value_pattern`, and `masking_strategy` (`type` `FULL` or `PARTIAL`, `replacement`, `prefix_length`, `suffix_length`) |

#### `apim_shared_policy_group` / `apim_shared_policy_group` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `steps` | list(object) | From APIM 4.13, a read returns the steps only to a caller with the `SHARED_POLICY_GROUP` `UPDATE` permission on the environment. A data source read with a token that lacks it returns no steps. For more information, see [Breaking changes and deprecations](../release-information/breaking-changes-and-deprecations.md) |

#### `apim_dictionary` / `apim_dictionary` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `manual.encrypted_properties` | map(object) | Resource only. Secret properties, keyed by the property key, each with a sensitive `value`. APIM encrypts the values and never returns them, so Terraform keeps the values it sent and doesn't detect a change made in the Console. A key can't appear in both `properties` and `encrypted_properties` |
| `manual.properties` | map(string) | Now optional, so a manual dictionary can hold only secret properties |
| `dynamic.encryption.encrypt_on_fetch` | bool | Encrypts every value the dictionary fetches from its provider. Default `false`. Omitting `encryption` keeps the current setting. Setting `encrypt_on_fetch = false` turns it off, and values that are already encrypted stay encrypted |

Guide: [Dictionary Encryption](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_dictionary-encryption). Repository mirror: `examples/use-cases/dictionary-encryption/`. For how APIM encrypts dictionary values, see [Dictionaries](../configure-and-manage-the-platform/gravitee-gateway/dictionaries.md#encrypt-dictionary-properties).

#### `apim_portal` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name` | string | `hrid` requires replacement when changed |
| `structure.top_navbar` | list(object) | The top navigation bar, in list order. Each entry takes `path`, `display_name`, and `visibility`. Omitting `structure` keeps the current navigation, including after an import. Set `top_navbar = []` to clear it |
| `active_theme_hrid` | string | HRID of the `apim_portal_theme` the portal uses. Setting it activates that theme and disables the other New Developer Portal themes of the environment. Leaving it unset deactivates the previous theme, and APIM re-enables another theme of the environment, or shows the default theme when there is none |
| `environment_id`, `organization_id`, `id` | string | `id` computed |

#### `apim_portal_listing` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `portal_hrid`, `hrid` | string | |
| `apis` | list(object) | One entry per published API: `api_hrid`, `location`, `order`, and `visibility` |

#### `apim_documentation_portal` and `apim_documentation_api` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `portal_hrid` or `api_hrid` | string | The portal or the API the page belongs to |
| `hrid`, `name`, `type`, `content` | string | `type` is `GRAVITEE_MARKDOWN`, `OPENAPI`, or `ASYNCAPI` |
| `location`, `order` | string, number | Placement in the navigation tree |
| `area` | string | `TOP_NAVBAR` (default) or `HOMEPAGE`. A portal page with `HOMEPAGE` is the portal's homepage. APIM accepts `HOMEPAGE` on portal pages only |
| `visibility` | string | `PUBLIC` or `PRIVATE` |

#### `apim_portal_link` and `apim_api_link` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `portal_hrid` or `api_hrid` | string | The portal or the API the link belongs to |
| `hrid`, `name`, `href` | string | `href` is the URL the link opens |
| `location`, `order` | string, number | `location` resolves in the portal navigation for a portal link, and in the API's navigation tree for an API link |
| `visibility` | string | `PUBLIC` or `PRIVATE` |

#### `apim_portal_theme` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name` | string | |
| `definition` | object | Required. `custom_css`, `font.font_family`, and `color` with `primary`, `secondary`, `tertiary`, `error`, `background.page`, and `background.card` |
| `logo`, `optional_logo`, `favicon`, `background_image` | string | Inline data URIs |

### Upgrade

```hcl
terraform {
  required_providers {
    apim = {
      source  = "gravitee-io/apim"
      version = "~> 1.2.0"
    }
  }
}
```

Then run:

```bash
terraform init -upgrade
terraform plan
```

### Compatibility

| Provider version | APIM version | Capability |
| --- | --- | --- |
| **1.2.x** | 4.13.x | **Full**: supports the New Developer Portal resources, `portal_navigation`, the new `apim_apiv4` settings, and dictionary encryption. Existing configurations continue to work |
| **1.2.x** | 4.10.x – 4.12.x | **Compatible**: existing configurations continue to work. These APIM versions don't serve the navigation structure, visibility, links, and themes that the New Developer Portal resources send, the new `apim_apiv4` settings, or dictionary encryption, so use them with APIM 4.13.x |

### Breaking changes

No resource schema attributes are removed or renamed.

## 1.1.0

**Terraform Registry:** [gravitee-io/apim](https://registry.terraform.io/providers/gravitee-io/apim/1.1.0)

Version **1.1.0** adds MCP resources and new group settings to the Gravitee APIM Terraform provider.

### Highlights

- **Two new managed resources** for MCP: `apim_catalog_mcp_server` and `apim_mcp_proxy`. Each resource has a matching data source.
- **New group settings:** `default_member_roles` and `ignore_members` on `apim_group`, and `ignore_groups` on `apim_apiv4` and `apim_application`.
- **APIM 4.12 and earlier don't support the MCP resources or the new group settings.**
- **Stricter validation:** `console_notification` on `apim_apiv4` now needs at least one event. See the breaking changes below.
- **Bug fixes:** an omitted `override_access` on `apim_apiv4` keeps the value APIM stores, the header values of a dynamic dictionary's HTTP provider are now sensitive, and a Gravitee Cloud token (`cloud_auth`) is checked against the `environment_id` and `organization_id` of every resource, not only the provider's.

### New resources

| Resource | Description | Reference (Terraform Registry) |
| --- | --- | --- |
| `apim_catalog_mcp_server` | An MCP server registered in the catalog. Its tools, prompts, and resources come back as read-only attributes | [apim_catalog_mcp_server](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/catalog_mcp_server) |
| `apim_mcp_proxy` | An MCP proxy. In `PROXY` mode it fronts one MCP server, and in `STUDIO` mode it exposes tools picked from MCP servers in the catalog | [apim_mcp_proxy](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/mcp_proxy) |

Guides: [MCP proxy and studio](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_mcp-studio) · [Group with default member roles](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_group-default-roles)

Repository mirrors: `examples/use-cases/mcp-studio/`, `examples/use-cases/group-default-roles/`.

### New and changed fields (by resource)

#### `apim_group` / `apim_group` (data source)

| Attribute path | Type | Notes |
| --- | --- | --- |
| `default_member_roles` | object | The role a member gets on joining the group, per scope, including members mapped from an identity provider. When omitted, the group's default roles in APIM stay as they are. When declared, it's the whole set: a scope left out loses its default role |
| `default_member_roles.api` | string | Default role on APIs |
| `default_member_roles.application` | string | Default role on applications |
| `default_member_roles.api_product` | string | Default role on API Products |
| `ignore_members` | bool | Resource only. When `true`, `members` isn't applied, so no member is added or removed. Use it for a group whose members an identity provider maps |

#### `apim_apiv4` and `apim_application`

| Attribute path | Type | Notes |
| --- | --- | --- |
| `ignore_groups` | bool | When `true`, `groups` isn't applied, and the API or application keeps the groups it has in APIM, such as groups set in the Console |

#### `apim_apiv4`

| Attribute path | Type | Notes |
| --- | --- | --- |
| `console_notification.events` | list(string) | Now required, with at least one event. To turn console notifications off, set `console_notification = null` |
| `listeners.http.paths.override_access` | bool | No default. When omitted, it keeps the value APIM stores instead of planning `false` |

#### `apim_dictionary`

| Attribute path | Type | Notes |
| --- | --- | --- |
| `dynamic.provider.http.headers.value` | string | Now sensitive, so Terraform hides it in plan output |

### Upgrade

```hcl
terraform {
  required_providers {
    apim = {
      source  = "gravitee-io/apim"
      version = "~> 1.1.0"
    }
  }
}
```

Then run:

```bash
terraform init -upgrade
terraform plan
```

### Compatibility

| Provider version | APIM version | Capability |
| --- | --- | --- |
| **1.1.x** | 4.13.x | **Full**: supports the MCP resources and the new group settings. The MCP resources need a license that includes them. Existing configurations continue to work, except a `console_notification` without events |
| **1.1.x** | 4.9.x – 4.12.x | **Compatible**: existing configurations continue to work, except a `console_notification` without events. These APIM versions don't support the MCP resources or the new group settings |

### Breaking changes

`console_notification.events` on `apim_apiv4` is now required and needs at least one event. A configuration that declares `console_notification` without events fails at plan time. To turn console notifications off, set `console_notification = null`.

No resource schema attributes are removed or renamed.

## 1.0.0

**Terraform Registry:** [gravitee-io/apim](https://registry.terraform.io/providers/gravitee-io/apim/1.0.0)

Version **1.0.0** is the first **Generally Available (GA)** release of the Gravitee APIM Terraform provider.

### Highlights

- **GA support model** for provider **1.0.x** (see [Compatibility & support](#compatibility--support)).
- **Two new managed resources:** `apim_group`, `apim_dictionary` (and matching data sources).
- **New optional attributes** on existing resources (API products, OpenTelemetry logs, console notifications, Kafka plan/listener fields, subscription consumer configuration, etc.).
- **Stricter HRID validation** and removal of **`metadata.hidden`** (see [Breaking changes & migration](#breaking-changes--migration)).

#### APIM version and “new fields”

On APIM **older than 4.12**, the provider still talks to the Automation API, but:

- Attributes that require a newer Management API may be **ignored on apply**, **fail at the API**, or **never appear in read-back**, depending on the field.
- Prefer **pinning** `version = "~> 1.0.0"` only when APIM is **≥ 4.12**, or **omit** new blocks/attributes in `.tf` when running against **4.9 – 4.11**.

### New resources

| Resource | Data source | Description | Examples (Terraform Registry) |
| --- | --- | --- | --- |
| [`apim_group`](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/group) | [`apim_group`](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/data-sources/group) | User groups and member roles per scope | [Simple Group](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_group) |
| [`apim_dictionary`](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/dictionary) | [`apim_dictionary`](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/data-sources/dictionary) | Manual or dynamic dictionaries for gateway properties | [Manual dictionary](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_dictionary-manual) · [Dynamic dictionary](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_dictionary-dynamic) |

Repository mirrors: `examples/use-cases/group-developers/`, `examples/use-cases/dictionary-manual/`, `examples/use-cases/dictionary-dynamic/`.

### New and changed fields (by resource)

Fields below are **new or changed since provider 0.5.x**. They are **additive** for Terraform state (no resource `schema_version` upgrade). Minimum APIM versions are indicative: validate against your Automation API deployment.

#### `apim_apiv4` / `apim_apiv4` (data source)

| Attribute path | Type | Min APIM (recommended) | Notes |
| --- | --- | --- | --- |
| `allow_multi_jwt_oauth2_subscriptions` | bool | 4.11+ | JWT/OAuth2 multi-plan subscriptions |
| `allowed_in_api_products` | bool | 4.11+ | HTTP Proxy APIs in API Products |
| `console_notification` | object | 4.11+ | |
| `console_notification.events` | list(string) | 4.11+ | |
| `console_notification.groups` | list(string) | 4.11+ | |
| `analytics.otel_logs` | object | 4.11+ | OpenTelemetry log export |
| `analytics.otel_logs.enabled` | bool | 4.11+ | |
| `analytics.reporter_metrics_enabled` | bool | 4.11+ | |
| `listeners.kafka.port` | number | 4.11+ | Kafka listener port |
| `plans.bootstrap_port` | number | 4.11+ | Kafka-oriented plan fields |
| `plans.broker_range_start` | number | 4.11+ | |
| `plans.broker_range_end` | number | 4.11+ | |
| `type` | string (enum) | 4.11+ | New API type value **`EDGE`** allowed |

**Removed (see migration):** `metadata.hidden`

**Unchanged (large nested areas):** `endpoint_groups`, `flows`, `listeners` (except `kafka.port`), `plans` (except Kafka broker fields), `pages`, `properties`, `members`, `services`, and others: no other schema path removals since 0.5.x.

Resource reference: [apim_apiv4](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/apiv4)

#### `apim_application` / `apim_application` (data source)

| Attribute path | Change | Notes |
| --- | --- | --- |
| _(no new paths)_ | - | |
| `metadata.hidden` | **Removed** | See migration |
| `settings.tls.client_certificate` | **Deprecated** (unchanged since 0.5.x) | Migrate to `client_certificates` |

Guides: [Simple application](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_application-simple) · [Application with group](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_application-with-group)

Resource reference: [apim_application](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/application)

#### `apim_shared_policy_group` / data source

| Attribute path | Change | Notes |
| --- | --- | --- |
| `api_type` | enum **+ `EDGE`** | New allowed value only |

Resource reference: [apim_shared_policy_group](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/shared_policy_group)

Guides: [SPG on API](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_spg-api) · [SPG rate limit](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_spg-ratelimit)

#### `apim_subscription` / data source

| Attribute path | Type | Min APIM (recommended) | Notes |
| --- | --- | --- | --- |
| `api_keys` | list(object) | 4.11+ | Custom API keys (API Key plans) |
| `api_keys.key` | string | 4.11+ | |
| `api_keys.expire_at` | string | 4.11+ | |
| `consumer_configuration` | object | **4.12+** | Push-plan consumer config |
| `consumer_configuration.channel` | string | **4.12+** | |
| `consumer_configuration.entrypoint_id` | string | **4.12+** | |
| `consumer_configuration.entrypoint_configuration` | string (JSON) | **4.12+** | |

Data source exposes `consumer_configuration` but not `api_keys` (read semantics).

Guides: [Subscription (JWT)](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_subscription) · [Subscription (API Key)](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_subscription-apikey)

Resource reference: [apim_subscription](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/resources/subscription)

#### `apim_group` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name`, `notify_members` | string / bool | |
| `members` | list | |
| `members.source`, `members.source_id` | string | IdP / memory source |
| `members.roles` | map(string) | Scope to role |
| `environment_id`, `organization_id`, `id` | string | `id` computed |

#### `apim_dictionary` _(new)_

| Attribute path | Type | Notes |
| --- | --- | --- |
| `hrid`, `name`, `description`, `type`, `deployed` | various | `MANUAL` or `DYNAMIC` |
| `manual.properties` | map(string) | Manual dictionary entries |
| `dynamic.provider.http` | object | URL, method, headers, JOLT `specification`, etc. |
| `dynamic.trigger.rate`, `dynamic.trigger.unit` | number / string | Poll interval |
| `environment_id`, `organization_id`, `id` | string | |

### Upgrade

```hcl
terraform {
  required_providers {
    apim = {
      source  = "gravitee-io/apim"
      version = "~> 1.0.0"
    }
  }
}
```

Then run:

```bash
terraform init -upgrade
terraform plan
```

Review [Breaking changes & migration](#breaking-changes--migration) before upgrading production workspaces.

### Compatibility & support

Wording follows the style of the platform [support model](https://documentation.gravitee.io/platform-overview/gravitee-platform/support-model) (12-month support per APIM minor).

#### Provider ↔ APIM ↔ Terraform / OpenTofu

| Provider version | APIM version | Capability | Terraform / OpenTofu |
| --- | --- | --- | --- |
| **1.0.x** | **4.12.x** | **Full**: all provider attributes supported against Automation API | **1.9+** / latest OpenTofu ([registry](https://registry.terraform.io/providers/gravitee-io/apim/latest)) |
| **1.0.x** | **4.9.x – 4.11.x** | **Compatible**: existing configurations continue to work. **New 1.0 attributes are not managed** (see [New fields](#new-and-changed-fields-by-resource)) | **1.9+** / latest OpenTofu |
| **0.5.x** | 4.11.x (and 4.10.x / 4.9.x without newest API features) | **Best effort only**: no standard maintenance commitment | 1.9+ / latest |
| **0.4.x** | 4.10.x / 4.9.x | **Best effort only** | 1.10+ / latest |
| **0.3.x and below** | 4.8.x – 4.10.x | **Little to no support**: upgrade strongly recommended | Not part of standard tests |

#### Support policy

| Provider line | Support level |
| --- | --- |
| **1.0.x** | **Standard maintenance**: bug fixes, security patches, and compatibility updates aligned with supported APIM minors. |
| **0.5.x**, **0.4.x** | **Best effort only**: no guarantee of fixes. Use only while blocked on migration to **1.0.x**. |


### Breaking changes & migration

Terraform **resource schema version remains 0**. There is **no automatic state upgrade** step in 1.0.0. Migration is **configuration and validation** cleanup plus APIM version alignment.

#### 1. HRID validation (stricter)

**What changed:** `hrid` (and the same pattern on nested HRIDs such as `plans.*.hrid`, `pages.*.hrid`) now must match:

```text
^[a-zA-Z0-9][a-zA-Z0-9_-]+[a-zA-Z0-9]$
```

Previously (0.5.x), values could **end with `-` or `_`** (for example `my-api-`, `api_v2_`).

**What users see** (example):

```text
Error: Invalid Attribute Value Match

  with apim_apiv4.example,
  on main.tf line 12, in resource "apim_apiv4" "example":
  12:   hrid = "my-api-"

Attribute hrid value must be valid according to the regex pattern:
^[a-zA-Z0-9][a-zA-Z0-9_-]+[a-zA-Z0-9]$
```

**Affected resources:** `apim_apiv4`, `apim_application`, `apim_shared_policy_group`, `apim_subscription`, `apim_group`, `apim_dictionary`.

**Migration:**

1. Find HRIDs ending with `-` or `_` (and fix exported HCL if you used [export tutorial](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/docgen_export-tutorial)).
2. Rename to a suffix that ends with a letter or digit (`my-api-v1`, `api_v2`).
3. Because `hrid` uses **replace-on-change**, expect **destroy + create** for that Gravitee object unless you use a careful import/rename runbook.

**Newly allowed:** HRIDs may **start with a digit** (for example `2api`) where the old rule required a leading letter.

#### 2. `metadata.hidden` removed

**What changed:** Nested attribute `metadata.hidden` removed from `apim_apiv4` and `apim_application`.

**What users see:**

- **Usually no Terraform error** if `hidden` remains inside a `metadata { ... }` block. Terraform drops unknown nested object keys before the provider runs ([Terraform type-system behavior](https://github.com/hashicorp/terraform/issues/33570)).
- **Silent behavior change:** `hidden = true` no longer affects the Management API. Metadata may appear visible in Console when users expected otherwise.

**Migration:**

- Remove all `hidden = ...` lines from `metadata` blocks (recommended for clarity).
- Update modules and export pipelines, and remove from examples such as:

  ```hcl
  metadata {
    hidden = false   # remove: ignored on 1.0.0
    name   = "email-support"
    # ...
  }
  ```

#### 3. Deprecated (not removed in 1.0.0)

| Attribute | Resource | Action |
| --- | --- | --- |
| `settings.tls.client_certificate` | `apim_application` | Plan shows **deprecation** warning. Migrate to `settings.tls.client_certificates` |

#### 4. Recommended migration checklist

| Step | Action |
| --- | --- |
| 1 | Confirm APIM version (target **4.12** for full 1.0 feature set). |
| 2 | Pin provider to `~> 1.0.0` and run `terraform init -upgrade`. |
| 3 | Fix HRIDs that fail the new regex (see above). |
| 4 | Remove `metadata.hidden` from all modules. |
| 5 | Replace deprecated `client_certificate` where used. |
| 6 | Run `terraform plan` in non-production. Resolve validation errors before apply. |
| 7 | Optionally adopt new resources/fields ([guides](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides)). |

**Not required for 1.0.0:** `terraform state rm`, state surgery, or `schema_version` migration (unchanged).

### Known limitations

* When you run `terraform plan` for APIs, several differences exist between state and remote. These do not impact runtime and will be fixed in upcoming patches.
  * State stores the dynamic properties service configuration as an encoded JSON string instead of plain JSON.
  * The encrypted properties payload is marked as changed because encrypted values replace unencrypted values.
  * Group members order changes (no runtime impacts) cannot be changed, addition must come last
  * All group members roles are returned (even if not set), following this specific order: API, APPLICATION, INTEGRATION (no runtime impacts) it is advised to set them all to avoid plan diff.

### Links

| Topic | URL |
| --- | --- |
| Provider registry (this release) | https://registry.terraform.io/providers/gravitee-io/apim/1.0.0 |
| Provider docs (latest) | https://registry.terraform.io/providers/gravitee-io/apim/latest/docs |
| OpenTofu | https://search.opentofu.org/provider/gravitee-io/apim/latest |
| All guides index | https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides |
