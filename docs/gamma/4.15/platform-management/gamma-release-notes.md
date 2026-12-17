---
description: Release notes for Gamma 4.15.
---

# Release Notes

For release and end-of-life dates, see [Support Model](https://documentation.gravitee.io/apim/release-information/support-model).

## 4.15 new features

The 4.15 release adds the following capabilities.

### Platform Management

The end user setting now controls whether the end user can be used in Observability. Each environment now has a switch that decides whether new users get a default application.

If you upgrade from a version earlier than 4.14.9, you can also upload your own policy and resource plugins as custom plugins, which 4.14.9 introduced. See [Custom policy and resource plugins](../../4.14/platform-management/gamma-release-notes.md#custom-policy-and-resource-plugins) in the 4.14 release notes and [Manage custom plugins](manage-custom-plugins.md).

#### Set how long a previous API key stays valid after a renewal

* **Security Plan Types** has a **Previous API key expiry** card that sets, per environment, how long a renewed API key's predecessor keeps working, so that consumers have time to roll out the new key.
* Enter the duration in hours, from 1 to 720 hours (30 days). When nothing is saved the value is 2 hours, so an upgrade changes nothing until you set one.
* The renew confirmations state the configured duration instead of a fixed figure. See [Configure Security Plan Types](configure-security-plan-types.md).

#### Disabling the end user setting hides it from Observability and masks saved dashboards

* With the end user setting off, it's hidden from the filter and facet catalogs, and Observability queries that name it are refused with an error.
* A dashboard saved with an end-user widget before the setting was turned off can still be read, but each end-user value in it is masked and returned as `null`.
* Sending a masked dashboard back unchanged is refused the same way, so remove the widget or enable the setting before updating the dashboard.

#### Default application on first login

* The first time a user signs in, Gravitee creates a **Default application** for them. The **Create a default application on first login** switch on the **Client Registration** page turns this on or off for one environment. It's on by default, and existing default applications are kept. See [Turn off default applications on first login](configure-client-registration.md#turn-off-default-applications-on-first-login).
* When the Management API's configuration sets `user.login.defaultApplication` to `false`, the switch is off and read-only in every environment. A configured `true` leaves it editable.
* When this switch is off, new consumers in the New Developer Portal cannot create an application during subscription, and without one they cannot subscribe. Turn the switch off only if your consumers can [create an application](https://documentation.gravitee.io/apim/developer-portal/new-developer-portal/create-an-application) first, or obtain one some other way.
