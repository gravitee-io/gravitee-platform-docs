---
description: Configure management settings from the Settings page of the API Management 4.14 Console. Learn what each setting controls.
metaLinks:
  alternates:
    - settings.md
---

# Settings

## Management settings

You can configure various management settings in the APIM Console **Settings** page with environment variables. For a complete list of these settings, see [Management settings list](settings.md#management-settings-list) below. Once you override these properties with environment variables, APIM Console configures them as read-only to prevent you from overwriting the new values in the interface.

{% hint style="info" %}
For array properties, separate your environment variable properties with a comma. For example: `my_var=item1,item2,item3`.
{% endhint %}

For example, you can override the analytics client timeout with either of the following environment variables:

```
gravitee_analytics_client_timeout=15000
gravitee.analytics.client.timeout=15000
```

### Management settings list

{% @github-files/github-code-block url="https://github.com/gravitee-io/gravitee-api-management/blob/master/gravitee-apim-rest-api/gravitee-apim-rest-api-model/src/main/java/io/gravitee/rest/api/model/parameters/Key.java" %}

## User settings

You can configure various user options:

* `user.login.defaultApplication`: `boolean` (default: `true`): `false` turns default application creation off in every environment and locks the per-environment setting in the Gamma console. `true` or no value leaves it to each environment's setting. You can't set the per-environment value, `application.defaultApplication.enabled`, with an environment variable. See [Default application configuration](../manage-organizations-and-environments/applications.md#default-application-configuration)
* `user.creation.token.expire-after`: `number` (default: `86400`): Number of seconds before the user registration token expires
* `user.reference.secret`: `32 characters` (default: `s3cR3t4grAv1t33.1Ous3D4R3f3r3nc3`): Secret used to generate a unique anonymous reference to a user; **You must change this value**
* `user.anonymize-on-delete:enabled`: `boolean` (default: `false`): If true, the user's first name, last name, and email are anonymized when a user is deleted
* `user.password.policy.pattern`: `regular expression`: The complexity rules a password must satisfy. See [Password Policy](../manage-organizations-and-environments/authentication/password-policy.md) for the default pattern and the rules it enforces
