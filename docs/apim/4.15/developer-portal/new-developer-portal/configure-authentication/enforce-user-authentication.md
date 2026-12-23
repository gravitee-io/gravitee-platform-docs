---
description: Enforce user authentication so only signed-in users can reach your New Developer Portal 4.13. Follow the steps to enable it.
---

# Enforce User Authentication

## Overview&#x20;

You can enforce user authentication to access your New Developer Portal. This limits access to your New Developer Portal to authenticated users only.

## Prerequisites&#x20;

* Install a self-hosted or hybrid instance of Gravitee APIM. For more information about installing Gravitee APIM, see [self-hosted-installation-guides](../../../self-hosted-installation-guides/ "mention") or [hybrid-installation-and-configuration-guides](../../../hybrid-installation-and-configuration-guides/ "mention").&#x20;
* Ensure that your installation of Gravitee APIM is version 4.10 or later. For more information about upgrading Gravitee APIM, see [upgrade-guides](../../../upgrade-guides/ "mention").
* Complete the steps in [configure-the-new-portal.md](../configure-the-new-portal.md "mention").
* Complete the steps in [configure-authentication-with-login-and-password.md](configure-authentication-with-login-and-password.md "mention") or [configure-authentication-with-sso.md](configure-authentication-with-sso.md "mention").

## Enforce user authentication&#x20;

To enforce user authentication, complete the following steps:&#x20;

* [#enforce-user-authentication-via-your-configuration-file](enforce-user-authentication.md#enforce-user-authentication-via-your-configuration-file "mention")
* [#enforce-user-authentication-via-the-apim-console](enforce-user-authentication.md#enforce-user-authentication-via-the-apim-console "mention")

### Enforce user authentication via your configuration file&#x20;

{% tabs %}
{% tab title="Docker" %}
1.  In your `gravitee.yaml` file, navigate to the `portal` section, and then add the following configuration:

    ```yaml
    portal:
      authentication:
        forceLogin:
          enabled: true
    ```
2.  Deploy your installation with your new configuration using the following command:

    ```bash
    docker compose up -d 
    ```
{% endtab %}

{% tab title="Helm" %}
1.  In your `values.yaml` file, navigate to the `api` section, and then add the following configuration:

    ```yaml
    api:
      env:
        - name: gravitee_portal_authentication_forcelogin_enabled
          value: "true"
    ```
2.  Deploy your installation with your new configuration using the following command:&#x20;

    ```bash
    helm upgrade gravitee-apim gravitee/apim \
      --namespace gravitee-apim \
      -f ./values.yaml \
      --set 'portal.ingress.annotations.nginx\.ingress\.kubernetes\.io/rewrite-target=null' \
      --wait \
      --timeout 5m
    ```
{% endtab %}
{% endtabs %}

### Enforce user authentication via the APIM Console&#x20;

1.  In the Console sidebar, click **Portal Settings**. The Portal Settings open in a new browser tab.

    <figure><img src="../../../.gitbook/assets/subscription-forms-console-portal-settings.png" alt="The Console sidebar with the Portal Settings entry"><figcaption></figcaption></figure>
2.  Click **Authentication**.

    <figure><img src="../../../.gitbook/assets/portal-settings-authentication.png" alt="The Authentication page of the Portal Settings, with Force authentication to access portal switched off, Show login form on portal switched on, and three identity providers listed"><figcaption></figcaption></figure>
3.  Turn on **Force authentication to access portal**.

    <figure><img src="../../../.gitbook/assets/portal-settings-authentication-force-login.png" alt="Force authentication to access portal switched on, with the Discard and Save buttons below it"><figcaption></figcaption></figure>
4.  Click **Save**.

## Send visitors straight to your identity provider

By default, visitors who aren't signed in are sent to the portal sign-in page. If exactly one identity provider is active and allowed for portal authentication, you can skip that page.

To skip the sign-in page, turn on **Skip Login display when single IdP**. Turn off **Show login form on portal** and **Allow User Registration**.

With **Force authentication to access portal** also on, the portal sends visitors to the identity provider as soon as they open a page that requires sign-in. No **Sign in** button is shown first. For more information, see [Configure authentication with SSO](configure-authentication-with-sso.md#activate-an-identity-provider-in-the-apim-console).

## Show APIs to every signed-in user

With authentication enforced, visitors who aren't signed in are sent to the sign-in page. To show an API to every signed-in user, add it to a folder that doesn't require authentication, keep the **Authentication is required to view selected APIs.** toggle off, and publish it. With the toggle on, only the API's members and the members of applications that subscribe to it see the API, and administrator rights don't change that. For more information, see [Manage Portal Navigation and APIs](../customize-the-navigation.md#api).

## Verification&#x20;

*   Log out of your New Developer Portal, and then try to access a page on your New Developer Portal. You are redirected to the login screen. <br>

    <figure><img src="../../../.gitbook/assets/devportal-new-portal-configure-auth-132.png" alt="The developer portal login panel, with username and password fields above the four identity provider buttons."><figcaption></figcaption></figure>
