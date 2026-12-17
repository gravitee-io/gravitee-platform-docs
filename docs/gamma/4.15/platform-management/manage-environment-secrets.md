---
hidden: false
noIndex: false
description: >-
  Environment secrets hold values that APIs and credentials reference. Follow
  the steps to create, rotate, list, and delete secrets with the Management API.
---

# Manage environment secrets

An environment secret is a value that Gravitee stores for one environment, encrypted, so that an API or a [credential](manage-credentials.md) can reference it without holding the value. You manage environment secrets with the Management API v2.

The API never returns a secret value. It returns the secret's key, its path, and its dates.

## Prerequisites

Before you manage secrets, ensure the following:

* Your role has the **SECRET** environment permission with the action you need: create, read, update, or delete.
* The key encryption key of the Management API is set. Without it, a request to create or update a secret fails. See [Configure the Gravitee secret provider](configure-the-gravitee-secret-provider.md).

## Secrets endpoints

All endpoints work on one environment. The base URL of the Management API v2 has one of the following forms:

* `/management/v2/environments/{envId}`
* `/management/v2/organizations/{orgId}/environments/{envId}`

The paths in the following table are relative to the base URL:

| Action | Method and path | Permission action |
| --- | --- | --- |
| Create a secret | `POST /secrets` | Create |
| List secrets | `GET /secrets` | Read |
| Get a secret | `GET /secrets/{secretId}` | Read |
| Rotate a secret | `PUT /secrets/{secretId}` | Update |
| Delete a secret | `DELETE /secrets/{secretId}` | Delete |

## Create a secret

Send a `key` and a `value`, which have the following limits:

* The **key** has 1 to 128 letters, digits, `.`, `_`, or `-`, starts with a letter or a digit, and is case-sensitive.
* The **value** is at most 64 KiB once encoded as UTF-8.

```bash
curl -X POST "https://<management-api-host>/management/v2/environments/<envId>/secrets" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "db-password",
    "value": "<the secret value>"
  }'
```

The response is `201`, and carries the `id`, `key`, `path`, `createdAt`, and `updatedAt` of the secret. The `path` is what a reference uses, for example `/gravitee/db-password:value?envId=DEFAULT`. When the environment already has a secret with that key, the response is `409`.

## List secrets

The list is sorted by key. A page holds at most 100 secrets. Use the `page` and `perPage` query parameters to move through pages. The default is page 1 with 10 secrets.

## Rotate a secret

To replace the value of a secret, send the new `value`. The key doesn't change.

```json
{
  "value": "<the new secret value>"
}
```

## Delete a secret

The response is `204`.

## Reference a secret

An API or a credential reads a Gravitee secret with the reference `/gravitee/{key}:value?envId={envId}`. The reference must name the `value` key and exactly one `envId`. A reference to the secret of another environment is refused.

In an API definition, use the reference in an expression:

```
{#secrets.get('/gravitee/<key>:value?envId=<envId>')}
```

When you create or update an API definition or a Shared Policy Group, Gravitee checks each secret reference with the following rules:

* A save that adds a reference to a Gravitee secret needs the **SECRET** permission with the read action.
* A save that moves or copies a stored reference to another place in the definition needs the read action.
* A save that enables a disabled step or flow that holds a stored reference needs the read action.
* A save that disables a step or flow that holds a stored reference needs no check.
* A reference whose path the Gateway builds per request also needs the read action, unless the path starts with fixed text that names a provider other than `gravitee`.
* The read action is still needed when the provider comes from an expression or is only partly fixed.
* The `envId` must be the environment of the definition, or the save is refused.
* Only the owner of a credential or an administrator can add a reference to the secret of that credential.
* The definition can use `#secrets` only in the form `{#secrets.get(...)}`. A save that adds any other use is refused with a `400` error. A use that the stored definition already had is refused too.
* A fixed reference that the definition already had at the same place, with the same enabled state, is kept whoever saves.
* A reference to a Gravitee secret whose path the Gateway builds per request needs the read action on every save, not only when it is added.

The checks apply when you create, update, import, migrate, or roll back an API. They also apply to Plans, API products, clusters, guardrails, and Shared Policy Groups. A Kubernetes resource that you apply or dry-run through the Automation API goes through the same checks, and Gravitee refuses it when a check fails.

{% hint style="warning" %}
A Plan, API product, or Shared Policy Group save checks only its own flows. Anyone who can edit those flows can set the context attribute that a per-request reference reads, and make the reference resolve any Gravitee secret in the environment. On an API that uses a per-request reference, give flow edit rights only to people who can read the secrets of the environment. A Shared Policy Group applies to every API that uses it.
{% endhint %}

To let running APIs pick up a rotated value without a redeploy, add `&renewable=true&reloadOnChange=true` to the reference:

```
{#secrets.get('/gravitee/<key>:value?envId=<envId>&renewable=true&reloadOnChange=true')}
```

Running APIs then pick up the new value on their next secret refresh. With the default Gateway settings, this takes up to 1 day and 15 minutes: `api.secrets.renewal.defaultSecretTtl` (1 day) plus `api.secrets.renewal.check` (15 minutes).

For the Gateway to resolve the reference, configure the Gravitee secret provider. See [Configure the Gravitee secret provider](configure-the-gravitee-secret-provider.md).
