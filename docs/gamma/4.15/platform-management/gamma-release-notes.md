---
description: Release notes for Gamma 4.15.
---

# Release Notes

For release and end-of-life dates, see [Support Model](https://documentation.gravitee.io/apim/release-information/support-model).

## 4.15 new features

The 4.15 release adds the following capabilities.

### Event Stream Management

* A Cluster connection with `DELEGATE_TO_BROKER` accepts `SCRAM-SHA-256` and `SCRAM-SHA-512` clients, as well as `PLAIN`, `AWS_MSK_IAM`, and `OAUTHBEARER`.

### Platform Management

The end user setting now controls whether the end user can be used in Observability.

If you upgrade from a version earlier than 4.14.9, you can also upload your own policy and resource plugins as custom plugins, which 4.14.9 introduced. See [Custom policy and resource plugins](../../4.14/platform-management/gamma-release-notes.md#custom-policy-and-resource-plugins) in the 4.14 release notes and [Manage custom plugins](manage-custom-plugins.md).

#### Disabling the end user setting hides it from Observability and masks saved dashboards

* With the end user setting off, it's hidden from the filter and facet catalogs, and Observability queries that name it are refused with an error.
* A dashboard saved with an end-user widget before the setting was turned off can still be read, but each end-user value in it is masked and returned as `null`.
* Sending a masked dashboard back unchanged is refused the same way, so remove the widget or enable the setting before updating the dashboard.
