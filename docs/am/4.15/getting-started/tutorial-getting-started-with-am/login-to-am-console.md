---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/getting-started/tutorial-getting-started-with-am/login-to-am-console
description: Reach the Access Management 4.14 Console at the host created during installation. Learn the layout and where security domain settings live.
---

# Log in to AM Console

## How to access AM Console

You access AM Console using the `GRAVITEEIO-AM-UI-HOST` URL created during installation.

{% hint style="info" %}
If you are running AM with [Docker Compose](../install-and-upgrade-guides/run-in-docker/docker-compose-install.md), the `GRAVITEEIO-AM-UI-HOST` URL is `https://localhost/am/ui`.
{% endhint %}

Starting with AM 4.15, AM doesn't create a default administrator account. Before you can log in, you must define at least one administrator user with the `ORGANIZATION_OWNER` role in the `security` section of the AM API configuration. For local testing only, use a plain-text password with `password-encoding-algo: none`. In production, use a BCrypt hash. See [Define an administrator user](../install-and-upgrade-guides/quick-install.md#define-an-administrator-user).

You can use this account to perform all the management tasks provided by AM, such as creating applications and identity providers, registering users, and configuring security.

{% hint style="info" %}
If you upgraded from an earlier version and kept `security.defaultAdmin: true`, the login details are still `admin / adminadmin`. Change this password.
{% endhint %}

You can manage administrators in the AM Console by going to **Organization settings > Settings > Providers**.

To log in:

1. Open AM Console.

<figure><img src="../../.gitbook/assets/gs-tutorial-getting-started-with-am-22.png" alt="AM Console login page"><figcaption><p>AM Console login page</p></figcaption></figure>

2. Log in with the administrator credentials. You are redirected to the AM Console dashboard for your default security domain.
3. If you want to change the security domain, open the user menu from the top bar and select the domain from the list.

## AM Console overview

The AM Console I is where you manage all aspects of your account and configuration. It consists of two distinct parts, the **security domain settings** and the **organization settings**.

{% hint style="info" %}
AM Console is accessible by `administrative users` you can manage in the **organization settings** section.
{% endhint %}

### Security domain settings

A security domain lets you manage your end users and their respective applications. It gives the ability to sign your users in by selecting multiple identity providers and building your own custom authentication and authorization journey to match your brand requirements and identity.

<figure><img src="../../.gitbook/assets/gs-tutorial-getting-started-with-am-23.png" alt="The domain Dashboard showing counters for logins, sign ups, users, and applications above a Login Activity chart."><figcaption><p>Access Management Dashboard</p></figcaption></figure>

The security domain settings includes several sections that you can navigate using the sidebar menu on your left.

| Section                         | Description                                                                                                                                                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dashboard                       | Activity of end-users. Sign-in activity, sign-up activity, user status repartition, top applications and more.                                                                                                                         |
| Applications                    | Manage your applications. You can register new applications, view existing ones, review settings, set up identity providers, branding, MFA and lot of advanced settings.                                                               |
| Settings → General              | Configure your security domain settings, especially the deployment configuration (sharding tags).                                                                                                                                      |
| Settings → Entrypoints          | Configure the target URLs of your security domain : hostname, path and virtual hosting options.                                                                                                                                        |
| Settings → Login                | Select which features will be available on the login page : forgot password, register, passwordless.                                                                                                                                   |
| Settings → Administrative roles | Grant access to specific areas of the security domain settings.                                                                                                                                                                        |
| Settings → Forms                | Configure HTML templates for sign in, sign up, forgot password pages and more. These templates can be defined for all your applications.                                                                                               |
| Settings → Emails               | Configure email templates for register confirmation, reset password, unlock account and more. These templates can be defined for all your applications.                                                                                |
| Settings → Flows                | Add policies that are executed as part of each authentication and authorization flow such as sign-in, sign-up, consent and more. You can call external APIs, notify 3rd parties, check users validity, enforce authorization rules, …​ |
| Settings → Providers            | Manage identity providers to authenticate users to your applications. Identity providers can be databases, APIs, social or enterprise tools (SAML, Active Directory, CAS, …​).                                                         |
| Settings → WebAuthn             | Configure passwordless settings based on the W3C recommendation.                                                                                                                                                                       |
| Settings → Multifactor Auth     | Configure multi-factor authentication (MFA) for your applications. You can use OTP, SMS, email and more.                                                                                                                               |
| Settings → Audit log            | View audit log of administrative tasks done in the AM console by administrators and end-users activity (sign-in, sign-up, reset password, account lock, consent, …​).                                                                  |
| Settings → User Accounts        | Configure security and extra management settings about user accounts. Brute force detection for authentication attempts. User registration and reset password customization.                                                           |
| Settings → Certificates         | Register certificates for your applications. Certificates are used to sign applications access tokens. Centralized certificates manager provides rotate signing keys mechanism.                                                        |
| Settings → Users                | Manage users' identities for your applications. View and create user profiles, perform password resets, block and delete users, and more.                                                                                              |
| Settings → Groups               | Manage users' groups for your applications. View and create groups and add members. Group information can be found in the access token and user profile.                                                                               |
| Settings → Roles                | Manage users' roles for your applications. Roles contain collections of permissions and can be assigned to users. Role information can be found in the access token and user profile.                                                  |
| Settings → SCIM                 | Configure SCIM protocol settings. The SCIM protocol is an application-level HTTP-based protocol for provisioning and managing identity data.                                                                                           |
| Settings → Scopes               | Manage OAuth 2.0 scopes catalog for your applications. Scope is a mechanism in OAuth 2.0 to limit an application’s access to a user’s account and data.                                                                                |
| Settings → Extension grants     | Manage OAuth 2.0 extension grants for your applications. Add new ways for your application to get access tokens such as token exchange.                                                                                                |
| Settings → Client Registration  | Configure OpenID Connect Dynamic Client Registration (DCR) specification. Select default options, create client templates and more.                                                                                                    |
| Settings → UMA                  | Configure UMA 2.0 protocol. User-Managed Access is about data sharing and protected-resource access by requesting parties.                                                                                                             |

### Security Domains

To access the security domains, open the user menu from the top bar and click **All Domains**.

The security domains overview displays all the domains available for the current environment. To access one specific security domain, click on its name.

<figure><img src="../../.gitbook/assets/gs-tutorial-getting-started-with-am-24.png" alt="The account menu open on the Dashboard, listing the current domain alongside All domains, Create domain, and Sign out options."><figcaption><p>Security Domains - All domains, or create new Domain</p></figcaption></figure>

### Environments

There are no settings for environments. An environment is only used to regroup security domains in a logical workspace. If you use the Community Edition distribution of AM, there are only the "default" environment and the dropdown menu on the top left corner is disabled.

### Organization settings

To access the organization settings, click on **Organization Settings** in the bottom left corner.

Here you can configure several aspects of your organization such as :

* AM Console access: How to log in to the console.
* [Administrative roles](../../guides/administration.md#roles-and-permissions-overview): Register new administrative users and manage their roles.
* Deployment configuration: Set up entrypoints and sharding tags for your AM gateway.

<figure><img src="../../.gitbook/assets/gs-tutorial-getting-started-with-am-25.png" alt="The organization Authentication settings, with Identity Providers set to Inline users and an empty Social providers list."><figcaption><p>Organization settings</p></figcaption></figure>

The Organization settings include several sections that you can navigate using the sidebar menu on your left.

| Section                         | Description                                                                                                                                                                                    |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Settings → General              | Configure how to authenticate to the AM console. By default, only one identity provider is registered, see **Settings → Providers** to add more.                                               |
| Settings → Administrative roles | Grant access to specific areas of the organization settings.                                                                                                                                   |
| Settings → Providers            | Manage identity providers to authenticate users to the AM console. Instead of using the default `Inline` one, you can use your enterprise Active Directory server to log in to the AM Console. |
| Settings → Audit log            | View audit log of administrative tasks done in the AM console by administrators.                                                                                                               |
| Settings → Users                | Manage administrators for the AM Console.                                                                                                                                                      |
| Settings → Groups               | Manage groups for the AM Console. Groups can be used to manage access to the organization.                                                                                                     |
| Settings → Roles                | Manage roles for the AM Console. Roles can be used to manage access to the organization.                                                                                                       |
| Settings → Sharding tags        | A sharding-tag determines how security domain will be deployed across multiple AM Gateway.                                                                                                     |
| Settings → Entrypoints          | Configure organization endpoints. An entrypoint allows you to display the url to use when end-user applications will contact the AM Gateway.                                                   |
