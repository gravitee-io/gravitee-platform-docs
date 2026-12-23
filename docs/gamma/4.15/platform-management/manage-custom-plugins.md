---
hidden: false
noIndex: false
description: Custom plugins add your own policies and resources to the Gravitee platform catalog. Follow the steps to upload, inspect, replace, and delete them.
---

# Manage custom plugins

A custom plugin is a policy or a resource that your organization adds to the catalog of the platform. You upload the same archive that your gateways install. The policy or resource then appears in the Policy Studio and in the resource lists of the organization's APIs, next to the plugins that ship with the platform.

The Management API never runs the code of a custom plugin. It reads only the files that describe the plugin: its manifest, its configuration schemas, its documentation, and its icon. It uses them to list the plugin, to render its configuration form, and to validate the configurations that use it. The gateways run the plugin, so you install the archive on each gateway that serves the APIs using it, as for any other plugin.

## Prerequisites

Before you begin, ensure you have met the following requirements:

* Your platform runs version 4.14.9 or later.
* You have a role that reads the organization's policies, to open the **Custom plugins** page. To upload a plugin, you need a role that creates them. To delete one, you need a role that deletes them. See [Manage roles](manage-roles.md).
* You have the plugin archive, a `.zip` or `.jar` file of 50 MB or less. See [Prepare the plugin archive](#prepare-the-plugin-archive).

## Understand how custom plugins work

The following rules apply to custom plugins:

* **Policies and resources only.** An archive that declares any other plugin type, such as an endpoint, an entrypoint, or a reporter, is refused.
* **Per organization.** A custom plugin belongs to the organization that uploaded it. Every environment of the organization sees it, and other organizations don't. If you delete an organization, its custom plugins are deleted with it.
* **One plugin per ID.** An archive whose plugin ID the organization already uses replaces that plugin. This is how you install a new version.
* **Installed plugins come first.** An archive whose plugin ID belongs to a plugin installed on the Management API is refused, because the installed plugin would hide it everywhere.
* **The gateways are unchanged.** When you upload a custom plugin, the archive isn't sent to any gateway. A gateway runs only the plugins installed in its own plugins directory. To install a plugin on a gateway, see [Deploy plugins](https://documentation.gravitee.io/apim/plugins/deployment).

{% hint style="warning" %}
Install the archive on your gateways before you deploy an API that uses the plugin. A gateway that doesn't have the plugin can't run the policy or the resource.
{% endhint %}

## Open the Custom plugins page

The page sits in the **Design** group of the **Organization** section, next to the organization's Policy Studio.

To open it, complete the following steps:

1. From the Gravitee platform console sidebar, select **Platform Management**.
2. Open the **Organization** section.
3. Under **Design**, select **Custom plugins**.

The page is listed only for a role that reads the organization's policies. The **Upload plugin** button appears only for a role that creates them, and the delete action only for a role that deletes them.

The page shows a banner that reads: "Custom plugins are never executed by the Management API. Install the same plugin on your gateways."

When the organization has no custom plugin yet, the page shows **No custom plugins yet**.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugins-empty.png" alt="The Custom plugins page with no custom plugins yet."><figcaption><p>The page shows this message until the organization uploads its first custom plugin.</p></figcaption></figure>

## Prepare the plugin archive

Upload the archive that you install on your gateways. The console accepts `.zip` and `.jar` files up to 50 MB.

The Management API reads the following files from the archive:

| File | Location | Description |
| ---- | -------- | ----------- |
| `plugin.properties` | Inside the plugin `.jar` at the root of the `.zip`, or at the root of a `.jar` uploaded alone | The plugin manifest. Required. |
| `schemas/*.json` | In the `schemas` folder of the `.zip` or of the `.jar`. A file in the `.zip` takes precedence over a file of the same name in the `.jar`. | The JSON schemas of the plugin's configuration. The console builds the configuration form from them, and the Management API validates configurations against them. |
| `docs/*` | In the `docs` folder of the `.zip` or of the `.jar` | The plugin documentation, shown in the Policy Studio. |
| Icon | At the root of the `.zip` or of the `.jar` | The image the manifest names in its `icon` key. |

The Management API ignores every other file, including the classes and the libraries of the plugin.

A `.zip` must hold exactly one `.jar` at its root. This is the layout of the archives that the Gravitee plugin build produces, for example:

```text
request-origin-header-policy-1.0.0.zip
├── request-origin-header-policy-1.0.0.jar   (holds plugin.properties)
├── request-origin-header.png
├── docs/
│   └── README.adoc
├── lib/
└── schemas/
    └── schema-form.json
```

### Manifest

The manifest must set the following keys:

| Key | Description |
| --- | ----------- |
| `id` | The plugin ID. Lowercase letters, digits, `.`, `_`, and `-` only, up to 128 characters. |
| `name` | The name shown in the console, up to 256 characters. |
| `version` | The plugin version, up to 64 characters. |
| `description` | A short description, up to 1,024 characters. |
| `type` | `policy` or `resource`. |
| `class` | The plugin class. The gateway loads it. The Management API requires the key but never loads the class. |

The Management API also reads the optional keys, such as `category` (up to 64 characters), `icon`, `schema`, `documentation`, and the keys that declare the phases a policy supports, such as `proxy` and `message`. When the manifest names a schema, a documentation file, or an icon, the archive must contain it.

### Icon

The icon must be a PNG or JPEG image, and the Management API checks the file content, not only its extension. An icon in any other format, such as SVG, is ignored: the plugin is uploaded without an icon, and the **Custom plugins** page shows a puzzle icon in its place.

### Schemas

The Management API validates the configurations of the organization's APIs against the schemas of a custom plugin. It therefore refuses schemas that could slow it down or make it fetch content. A schema must meet the following requirements:

* Each schema file must be a valid JSON object.
* Every `pattern` and `patternProperties` key must be a valid regular expression of 512 characters or fewer.
* `$ref`, `$dynamicRef`, and `$recursiveRef` must point inside the schema, with a value that starts with `#`.
* Only the root of a schema can set `$id`, `$anchor`, or `$dynamicAnchor`.
* `$schema` must name a standard `json-schema.org` meta-schema.

### Size limits

The following limits apply to an archive and the files in it:

| Limit | Value |
| ----- | ----- |
| Archive size | 50 MB |
| Decompressed size of the archive | 256 MB |
| Number of entries | 10,000 |
| `plugin.properties` | 64 KB |
| Each schema file | 1 MB |
| Each documentation file | 1 MB |
| Icon | 512 KB |
| All schemas and documentation files together | 4 MB |

## Upload a custom plugin

To upload a custom plugin, complete the following steps:

1. On the **Custom plugins** page, select **Upload plugin**.
2. In the **Upload plugin** dialog, drag and drop the archive, or select **Choose file** to browse for it.
3. Select **Upload**.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugins-upload.png" alt="The Upload plugin dialog with a policy archive selected."><figcaption><p>The dialog takes the same archive that you install on your gateways, up to 50 MB.</p></figcaption></figure>

The console confirms with the plugin's name and version, for example `Request Origin Header 1.0.0 installed`, and the plugin appears in the list.

When the archive is refused, the dialog keeps it selected and shows the reason under it. See [Troubleshoot an upload](#troubleshoot-an-upload).

<figure><img src=".gitbook/assets/gamma-platform-custom-plugins-upload-error.png" alt="The Upload plugin dialog showing an error message under the selected archive."><figcaption><p>An archive is refused when its plugin ID already belongs to a plugin installed on the Management API.</p></figcaption></figure>

## Read the list of custom plugins

The table lists the organization's custom plugins, with the following columns:

| Column | Description |
| ------ | ----------- |
| Icon | The plugin icon, or a puzzle icon when the plugin has none. |
| **Name** | The plugin name. Select it to open the plugin's details. |
| **Plugin ID** | The `id` of the manifest. |
| **Type** | `Policy` or `Resource`. |
| **Version** | The `version` of the manifest. |
| **Category** | The `category` of the manifest, or **&#x2014;** when it has none. |
| **Updated** | When the plugin was last uploaded. |

The **All**, **Policies**, and **Resources** buttons filter the list by type.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugins-list.png" alt="The Custom plugins list with a custom policy and a custom resource."><figcaption><p>The filter buttons narrow the list to policies or to resources.</p></figcaption></figure>

## Inspect a custom plugin

Select a plugin's name to open its details panel. The header shows the plugin's name, ID, version, type, and description. The panel then lists the following sections:

* **Manifest**. The optional keys of `plugin.properties`, such as the category, the icon, and the phases a policy supports. The required keys appear in the header instead, and the `class` key isn't shown.
* **Schemas**. Each schema file of the archive, by name.
* **Documentation**. Each documentation file of the archive, by name.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugin-details.png" alt="The details panel of the Request Origin Header policy."><figcaption><p>The panel lists the manifest keys, the schemas, and the documentation files of the archive.</p></figcaption></figure>

## Install a new version of a custom plugin

To install a new version, upload its archive as described in [Upload a custom plugin](#upload-a-custom-plugin). The organization keeps one version of each plugin: an archive with a plugin ID that the organization already uses replaces the stored plugin, its schemas, and its documentation.

The new schemas apply to the next validation of each API that uses the plugin. Existing API configurations aren't changed. Before you replace a plugin, check that the configurations of the APIs that use it still match the new schemas.

Install the new version on your gateways too. The console doesn't know which version a gateway runs.

## Use a custom plugin in an API

A custom plugin appears wherever the Gravitee platform console lists the plugins of its type, as in the following cases:

* A custom policy appears in the policy catalog of the Policy Studio, under its category, together with the policies installed on the platform. This covers the organization's [platform policies](manage-platform-policies.md) and the flows of its APIs.
* A custom resource appears in the list of resources you can add to an API.

The console builds the configuration form of a custom plugin from its schema, as it does for an installed plugin.

<figure><img src=".gitbook/assets/gamma-platform-custom-policy-in-studio.png" alt="The Policy Studio with the Request Origin Header policy and its configuration form."><figcaption><p>The Header name, Header value, and Override an existing header fields come from the plugin's schema.</p></figcaption></figure>

A custom policy runs on the phases that its manifest declares, as an installed policy does. When the manifest names a license feature in its `feature` key, the policy is subject to the same license checks as an installed policy that names this feature.

## Delete a custom plugin

To delete a custom plugin, complete the following steps:

1. On the **Custom plugins** page, select the delete icon at the end of the plugin's row.
2. In the **Delete a custom plugin** dialog, select **Delete**.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugin-delete.png" alt="The Delete a custom plugin dialog for the Partner Directory plugin."><figcaption><p>The console asks you to confirm before it deletes the plugin.</p></figcaption></figure>

The console confirms with `Custom plugin deleted`.

{% hint style="warning" %}
The console doesn't check whether APIs use the plugin before it deletes it, and it leaves those APIs and the gateways unchanged. Once the plugin is deleted, the Policy Studio no longer lists it, and its configuration can no longer be validated. Upload the archive again before you edit an API that uses it.
{% endhint %}

## Review custom plugin changes in the audit trail

Each upload and deletion records an event in the audit trail of the organization:

| Event | When |
| ----- | ---- |
| `CUSTOM_PLUGIN_CREATED` | A plugin ID is uploaded for the first time in the organization. |
| `CUSTOM_PLUGIN_UPDATED` | An upload replaces a plugin. |
| `CUSTOM_PLUGIN_DELETED` | A plugin is deleted. |

The **Target** column shows the plugin ID, for example `CUSTOM_PLUGIN: request-origin-header`. The event records the plugin's type, ID, name, and version, and the SHA-256 checksum of the uploaded archive. Compare the checksum with the archive installed on your gateways to check that they run the same file. The JSON Patch of a `CUSTOM_PLUGIN_UPDATED` event shows what the new upload changed.

<figure><img src=".gitbook/assets/gamma-platform-custom-plugin-audit-event.png" alt="The Audit event panel of a CUSTOM_PLUGIN_UPDATED event."><figcaption><p>The JSON Patch replaces the checksum and the version, and the User field is obscured in this example.</p></figcaption></figure>

These events appear on the Audit page of the **Organization** section. The event type filter of that page doesn't list them, so look them up by their **Event** or **Target** column. For more information, see [Review organization and environment audit logs](review-audit-logs.md).

## Troubleshoot an upload

The following table lists the most common reasons for refusing an archive, with the message the dialog shows:

| Message | Cause and fix |
| ------- | ------------- |
| `A policy plugin with id [<id>] is already installed on the Management API: a custom plugin cannot replace it.` | A plugin installed on the Management API uses this ID. Give your plugin another ID, in its manifest and on your gateways. |
| `Plugin type '<type>' is not supported: only policy and resource plugins can be uploaded` | The manifest declares another plugin type. |
| `Plugin archive does not contain a plugin.properties manifest` | The manifest is missing, or it isn't inside the `.jar` at the root of the `.zip`. |
| `Plugin archive must contain a single root-level jar, found <n>` | The `.zip` holds several `.jar` files at its root. Move the libraries into the `lib` folder. |
| `Plugin manifest plugin.properties is missing the required key '<key>'` | Add the key to the manifest. See [Manifest](#manifest). |
| `Plugin manifest key '<key>' is longer than <n> characters` | Shorten the value. |
| `Plugin id '<id>' must match [a-z0-9._-]+` | Use only lowercase letters, digits, `.`, `_`, and `-` in the plugin ID. |
| `Plugin manifest declares <schema, documentation, or icon> '<file>' but the archive does not contain it` | Add the file to the archive, or fix its name in the manifest. |
| `Plugin icon '<file>' is not a <image/png or image/jpeg> image` | The icon content doesn't match its extension. |
| `Plugin schema <file> is not valid JSON` or `must be a JSON object` | Fix the schema file. |
| `Plugin schema <file> has a pattern longer than 512 characters` or `has a pattern that does not compile` | Fix the regular expression. |
| `Plugin schema <file> has a $ref outside the schema itself: only '#...' references are allowed` | Inline the referenced schema, or move it under the root of the same schema. |
| `Plugin archive exceeds the maximum size of <n> bytes` | The archive is larger than 50 MB. See [Size limits](#size-limits). |

## Verification

To verify that custom plugins work, complete the following steps:

1. On the **Custom plugins** page, upload an archive as described in [Upload a custom plugin](#upload-a-custom-plugin).
2. Confirm that the console reports the plugin's name and version followed by `installed`, and that the plugin appears in the list.
3. Select the plugin's name, and confirm that the details panel shows its name, ID, version, and type.
4. If the plugin is a policy, open the organization's Policy Studio, and confirm that the policy appears in the catalog under its category. See [Manage platform policies](manage-platform-policies.md).
5. If you uploaded the archive only to test, select the delete icon at the end of the plugin's row, and select **Delete** in the dialog. Confirm that the console reports `Custom plugin deleted`.

## Next steps

* [Manage platform policies](manage-platform-policies.md). Apply a custom policy to every API of the organization.
* [Deploy plugins](https://documentation.gravitee.io/apim/plugins/deployment). Install the plugin archive on your gateways.
* [Manage roles](manage-roles.md). Grant the permissions that read, create, and delete the organization's policies.
