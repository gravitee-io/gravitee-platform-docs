---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/H4VhZJXn1S232OEmh8Wv/getting-started/install-and-upgrade-guides/quick-install
description: Install Access Management 4.14 quickly on a clean environment. Compare installing with RPMs, Docker, or Kubernetes and follow your chosen path.
---

# Quick Install

## Overview

This tutorial assumes you are starting a clean installation and have no existing Access Management data.

## Define an administrator user

{% hint style="warning" %}
Starting with AM 4.15, AM no longer creates a default `admin` / `adminadmin` user. Before you can log in to AM Console, you must define at least one administrator user with the `ORGANIZATION_OWNER` role and a password.
{% endhint %}

Declare the administrator in an in-memory identity provider. Add it to the `security` section of the AM API `gravitee.yml` file, or use the equivalent environment variables or Helm values.

### Local testing

To use a plain-text password, set `password-encoding-algo` to `none`. Never use this setting in production.

```yaml
security:
  defaultAdmin: false
  providers:
    - type: memory
      enabled: true
      password-encoding-algo: none # local testing only
      users:
        - user:
          username: admin
          firstname: Administrator
          lastname: Administrator
          password: <your-password>
          role: ORGANIZATION_OWNER
```

### Production

Use `BCrypt` and provide a BCrypt hash for the password. The hash must use the `$2a$` prefix only.

```yaml
security:
  defaultAdmin: false
  providers:
    - type: memory
      enabled: true
      password-encoding-algo: BCrypt
      users:
        - user:
          username: <your-admin-username>
          firstname: <first name>
          lastname: <last name>
          password: <BCrypt hash>
          role: ORGANIZATION_OWNER
```

For more information, see [Configure AM API](../configuration/configure-am-api/README.md#security) and [The default administrator account is disabled by default](breaking-changes-for-access-management.md).

## Install with RPMs

{% code overflow="wrap" %}
```sh
curl -sSL https://raw.githubusercontent.com/gravitee-io/scripts/master/am/4.x/install.sh | bash
```
{% endcode %}

Define the administrator user in `gravitee.yml` before you start AM API. For more information, see [Install on Red Hat.](install-on-red-hat.md)

## Install with Docker

{% code overflow="wrap" %}
```sh
curl -sSL https://raw.githubusercontent.com/gravitee-io/graviteeio-access-management/master/docker/launch.sh | bash
```
{% endcode %}

The launch script starts AM with no administrator user. Define one by following [Docker Compose Install](run-in-docker/docker-compose-install.md#define-an-administrator-user) before you log in. For more information, see [Run in Docker.](run-in-docker/README.md)

## Install with Kubernetes

The chart doesn't deploy a database. Before you install it, prepare MongoDB or a relational database that AM supports, and configure it in your Helm values file, as described in [Configure backend](deploy-in-kubernetes.md#configure-backend).

```sh
# Add Gravitee charts repository
$ helm repo add graviteeio https://helm.gravitee.io

# And install, with the values file that configures your database
$ helm install graviteeio-am4x graviteeio/am -f values.yaml
```

Add the administrator user to your Helm values file, as described in [Update the default users](deploy-in-kubernetes.md#update-the-default-users). For more information, see [Deploy in Kubernetes.](deploy-in-kubernetes.md)
