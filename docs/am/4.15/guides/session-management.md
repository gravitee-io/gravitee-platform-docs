---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/guides/session-management
description: Access Management 4.14 stores a signed-in user in an HTTP session for a set period. Learn the session layers and how to invalidate one.
---

# Session Management

## Overview

When a user is signing in, AM stores the fact that the user is authenticated for a certain period of time in an **HTTP Session**.

This mechanism avoids the need for the user to re-authenticate every time they want to perform some actions. The same principle applies to your application or when you use an external identity provider such as Facebook, Twitter, etc.

{% hint style="info" %}
By default, the session lasts 30 minutes. You can change this value via the Gateway's `gravitee.yml` file (see the [configuration section](../getting-started/configuration/configure-am-gateway/README.md)).
{% endhint %}

## Session cookie option

The session cookie option allows the end user to consent to a "remember me" feature by enabling the corresponding checkbox. With this option selected, the user is not logged out of an application after a period of idling.

The "remember me" feature implements the following:

* If an end user enables **Remember me**, the session cookie that is provisioned for that session is set to the corresponding expiration configured at the security domain level.
* If an end user disables **Remember me**, the session cookie that is provisioned for that session is set to the corresponding expiration configured in `gravitee.yml`.

## Session layers

There are three-session layers you need to consider when you want to sign-out your users:

1. **Application session**: This layer lies in your application after your users have been authenticated from AM. For traditional web applications, this session is stored via HTTP cookies (JSESSIONID, PHPSESSID, ASP.NET\_SessionId). For SPA applications this information can be stored in memory or via storage. It’s up to you to clean everything if you want to log out your users.
2. **GraviteeAM session**: A session is created for every authenticated user and this information is inside an HTTP cookie. This cookie acts as Single Sign-on (SSO) cookie and lets you remember your users and automatically authenticate your users across applications.

{% hint style="info" %}
To automatically authenticate your user across applications (SSO), your applications must share the same identity provider.
{% endhint %}

3. **Identity Provider session**: If your application is configured to use a [social identity provider](identity-providers/social-identity-providers/README.md) to authenticate a user, the identity provider will create a session in addition to the AM one. When users attempt to sign in with any of these providers and they are already signed into the provider, they will not be prompted again to sign in.

### Invalidate session

Application session layer: It is up to you to clean everything if you want to log out your users.

AM and identity provider sessions: Refer to the logout section below to learn how to invalidate these.

## Logout

### Invalidate session

Authenticated users who want to invalidate their session can call the following URL: `https://AM_GATEWAY_HOST/{domain}/logout`.

{% hint style="info" %}
By default, access tokens and refresh tokens are not revoked. You can add the `invalidate_tokens=true` query parameter to the request to invalidate current user tokens.
{% endhint %}

### Redirect users after logout

You can specify the `post_logout_redirect_uri=http://myApp/logoutCallback` or `target_url=http://myApp/logoutCallback` query parameter to redirect the user to your application after logout.

{% hint style="info" %}
The URL must match one of the **Post logout redirect URIs** registered on the application or, if the application has none, on the security domain. Otherwise, AM rejects the request with `invalid_request`. This restriction prevents vulnerabilities such as redirects to unsafe websites.
{% endhint %}

### Single logout

Single logout lets your end users sign out of both their Gravitee AM session and the social identity provider (configured in your application) with a single action.

To enable the single logout feature:

1. Log in to AM Console.
2. Select your application and click **Settings > General**.
3. Switch on **Single Sign Out** and click **SAVE**.

Call the default logout endpoint and your users will be logout at both places.

#### Limitations

Currently, only the following identity providers are compatible with the Single Sign Out feature:

* Certified OpenID Connect provider
* Azure AD

Post-based OpenID Connect logout isn't supported in the Gravitee API Management (APIM) Console and Developer Portal. When a user signs out, APIM redirects the user's browser to the identity provider's logout URL: for a generic OpenID Connect identity provider, the URL configured in the **UserInfo Logout Endpoint** field of the identity provider settings, and for a Gravitee AM identity provider, the logout endpoint of the security domain. The APIM Console and Developer Portal don't send a POST request to the identity provider's logout endpoint. As a workaround, set the **UserInfo Logout Endpoint** field to a logout URL that the identity provider accepts through a browser redirect.
