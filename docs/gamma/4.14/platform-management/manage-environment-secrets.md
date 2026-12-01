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

Before you manage secrets, complete the following steps:

* Ensure your role has the **SECRET** environment permission with the action you need: create, read, update, or delete.
* Set the key encryption key of the Management API. Without it, a request to create or update a secret fails. See [Configure the Gravitee secret provider](configure-the-gravitee-secret-provider.md).

## Secrets endpoints

All endpoints work on one environment, under `/environments/{envId}/secrets`. The following table lists the endpoints:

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

```json
{
  "key": "db-password",
  "value": "<the secret value>"
}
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

For the gateway to resolve the reference, configure the Gravitee secret provider. See [Configure the Gravitee secret provider](configure-the-gravitee-secret-provider.md).
