---
description: Release notes for Gamma 4.15.
---

# Release Notes

For release and end-of-life dates, see [Support Model](https://documentation.gravitee.io/apim/release-information/support-model).

## 4.15 new features

The 4.15 release adds the following capabilities.

### Platform Management

The end user setting now controls whether the end user can be used in Observability, and organizations can add their own policies and resources to the platform catalog.

#### Disabling the end user setting hides it from Observability and masks saved dashboards

* With the end user setting off, it's hidden from the filter and facet catalogs, and Observability queries that name it are refused with an error.
* A dashboard saved with an end-user widget before the setting was turned off can still be read, but each end-user value in it is masked and returned as `null`.
* Sending a masked dashboard back unchanged is refused the same way, so remove the widget or enable the setting before updating the dashboard.

#### Custom policy and resource plugins

* Upload a policy or resource plugin archive on the **Custom plugins** page, in the **Design** group of the **Organization** section, and use it in the Policy Studio and in the resources of the organization's APIs.
* The Management API never loads the plugin's code. It reads only its manifest, schemas, documentation, and icon. Install the same archive on your gateways.
* Uploading an archive with the same plugin ID installs a new version. A plugin ID used by a plugin installed on the Management API is refused.
* Uploads, replacements, and deletions are recorded in the organization's audit trail, with the SHA-256 checksum of the archive.

For more information, see [Manage custom plugins](manage-custom-plugins.md).
