---
description: Changelogs
metaLinks:
  alternates:
    - changelog.md
---


# Terraform changelog
<!--INSERT_BELOW-->
## v1.3.0

### Features
* feat(apiv4): add portal navigation overlays, tests and guide
* feat(apiv4,application): add ignore_groups to leave groups to the Console
* feat(dictionary): hold encrypted values against masked reads (EXT-209)
* feat(documentation): add documentation resource overlays and acceptance tests
* feat(group): add default_member_roles and ignore_members
* feat(portal): add portal resource overlays and acceptance tests
* feat(portal-listing): add portal listing overlays and acceptance tests
* feat: bring support for MCP proxies
* feat: manage authorization PDPs
* feat: manage authorization entities
* feat: manage authorization policies
* feat: manage authorization schemas
* feat: manage the next-gen developer portal
* feat: sync the OAS with APIM 4.14.x, AIM 6.0.0 and AuthZ 3.25.3

### Bug Fixes
* fix(GKO-3100): suppress empty response_templates.headers map drift
* fix(GKO-3219): align portal listing update locations with portal navigation
* fix(apiv4): keep the override_access APIM stores when it is not configured
* fix(apiv4): reject a console notification without events at plan time
* fix(cloud): validate resource scope against cloud token at apply time
* fix(dictionary): keep encrypted values in state now that APIM reads them masked
* fix(dictionary): mark HTTP provider header values as sensitive
* fix(group,apiv4,application): keep plans and imports clean when the platform owns members or groups
* fix(mcp): rename connection and send authentication write-only
* fix: add a plan modifier that ignores the JSON fields a configuration leaves out
* fix: address PR #136 review feedback on portal resources
* fix: compare JSON numbers exactly and let a left-out type or policy keep the stored JSON
* fix: ignore the plugin defaults APIM saves into JSON configurations
* fix: keep MCP proxies working on APIM 4.13 and planning cleanly on 4.14
* fix: keep the properties the dynamic properties service adds to an API
* fix: keep the stored MCP proxy flags when anything else changes
* fix: keep the stored encrypted and dynamic flags of API properties when planning
* fix: leave the properties the dynamic properties service adds to APIM
* fix: read every OAS through the GitHub API with a token
* fix: review changes
* fix: send X-Gravitee-Set-Hrid on Terraform 1.16 export import

### Other
* docs(examples): add end-to-end next-gen portal use case
* docs(guides): name the strings a secret URI stands for
* docs: describe the fields APIM fills so the text holds on data sources
* docs: give the APIM 4.14.x default and the 4.14.x CI line
* docs: give the memory the acceptance cluster takes
* docs: guide and use case for authorization as code
* docs: list the IgnoreUndeclaredFields plan modifier as hand-written
* docs: protect an API with Gravitee AM access tokens
* docs: refresh CLAUDE.md architecture and CI matrix details
* docs: run the acceptance cluster with gck
* docs: warn that an encryptable property plans a change after every apply
* test(apiv4): ignore override_access on import verification
* test: add test for groovy policy idempotency
* test: compare the plan, not the stored JSON, after an import
* test: cover the plugin defaults APIM fills in configurations
* test: match the reworded authz findings in the refused tests
* test: plan the import with an import block in a separate working directory
* test: read a portal's navigation under that portal when APIM serves it
* test: reorder the entity's parents by index in the reordered-lists test
* test: use a path mapping template APIM master accepts



## v1.2.0

### Features
* feat(portal): add the apim_portal resource and data source to manage a next-gen developer portal, its top navigation bar and its active theme
* feat(portal-listing): add the apim_portal_listing resource and data source to publish APIs in the portal navigation
* feat(documentation-portal): add the apim_documentation_portal resource and data source for portal pages and the homepage
* feat(documentation-api): add the apim_documentation_api resource and data source for API documentation pages
* feat(portal-link): add the apim_portal_link resource and data source for links in the portal navigation
* feat(api-link): add the apim_api_link resource and data source for links in the API documentation
* feat(portal-theme): add the apim_portal_theme resource and data source
* feat(apiv4): add portal_navigation and the APIM 4.13 settings path_mappings, request_validation, cors.allow_private_network, connection_events and tracing.redaction
* feat(dictionary): add encrypted_properties to manual dictionaries and encrypt_on_fetch to dynamic dictionaries


## v1.1.0

### Features
* feat(apiv4,application): add ignore_groups to leave groups to the Console
* feat(group): add default_member_roles and ignore_members
* feat: bring support for MCP proxies

### Bug Fixes
* fix(GKO-3100): suppress empty response_templates.headers map drift
* fix(apiv4): keep the override_access APIM stores when it is not configured
* fix(apiv4): reject a console notification without events at plan time
* fix(cloud): validate resource scope against cloud token at apply time
* fix(dictionary): mark HTTP provider header values as sensitive
* fix(group,apiv4,application): keep plans and imports clean when the platform owns members or groups
* fix(mcp): rename connection and send authentication write-only
* fix: send X-Gravitee-Set-Hrid on Terraform 1.16 export import

### Other
* docs(guides): name the strings a secret URI stands for
* test(apiv4): ignore override_access on import verification
* test: add test for groovy policy idempotency


## v1.0.0

### Features

* Add multiple certificate support and rotation acceptance test
* Allow binding groups to APIs and Applications
* Custom API key field
* Dictionary
* Export to HCL
* Groups
* Manage API Keys with revocation
* Support of API console notifications
* Webhook APIs

### Bug Fixes

* Remove the beta status
* Add an example for HTTP Proxy with shared endpoint configuration
* Add branch name to Slack notifications
* Add missing fields for analytics and native plan
* Forbid changes to immutable fields and add test for them
* Handle trailing slash in listener
* SSL changes in APIM

### Documentation

* Add link and description for OpenTofu prerequisite
* Move issue tracking to contribution doc


## 0.5.x

### Features

* Application supports multiple mTLS client certificates with optional start/end dates
* Subscription metadata support
* Experimental: API HCL export

### Improvements

* More tutorials in the registry docs
* `failure_condition` and `force_next_endpoint_on_failure` have been added to the API's failover configuration

### Bugs

* Subscription `plan_hrid` update is silently ignored by the API

### Notable changes

* The endpoint name is now mandatory
* Flow phase, hence flow property `connect` has been renamed to `entrypoint_connect` for `NATIVE` APIs
