---
hidden: false
noIndex: false
description: >-
  This page contains the changelog entries for AM 4.15.0 and any future minor or
  patch AM 4.15.x releases.
---

# AM 4.15.x

## Gravitee Access Management 4.15.0

<details>

<summary>Breaking changes</summary>

* Certificate-based authentication (CBA) accepts the login callback only when its host is a domain virtual host or is listed in the new gateway setting `auth.cba.trustedCallbackHosts`. A custom `cba_login` template must include the CSRF token field. For the required actions, see [Breaking Changes for Access Management](../../getting-started/install-and-upgrade-guides/breaking-changes-for-access-management.md).

</details>
