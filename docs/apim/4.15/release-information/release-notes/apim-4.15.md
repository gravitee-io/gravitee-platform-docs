---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## New Features

APIM 4.15 adds the following features.

#### **Skip Login Display When Single IdP**

* This eliminates a step in the sign-in experience for environments that rely exclusively on SSO with a single provider, sending visitors who click **Sign in** directly to the identity provider instead of showing the login page.
* On the **Authentication** page in the APIM Console, the **Skip Login display when single IdP** toggle is available when exactly one identity provider is active and allowed for portal authentication. Turn on this toggle to enable the direct redirect.
* This feature applies to the Developer Portal in Self-Hosted and Hybrid installations of Gravitee APIM.
* The setting takes effect only when the local login form and self-registration are both turned off.
* If zero or more than one portal-eligible identity provider is active, the toggle is grayed out, but the value is preserved and takes effect if the provider count returns to one.
* If **Force authentication to access portal** is also on, visitors are sent to the identity provider as soon as they open a page that requires sign-in.
