---
hidden: false
noIndex: false
description: >-
  Configure the Gravitee secret provider so the Management API encrypts
  environment secrets and the Gateway reads them. Follow the steps to set both.
---

# Configure the Gravitee secret provider

Environment secrets are encrypted before Gravitee stores them. Each organization gets its own random data key, and secret values are encrypted with AES-256-GCM under that key. The data key is stored in the database, wrapped by a key encryption key (KEK).

## How Gravitee encrypts secrets

The following diagram shows where each key lives and what it protects:

```mermaid
flowchart LR
    subgraph cfg["gravitee.yml or environment variable"]
        KEK["Key encryption key (KEK)<br/>api.secrets.encryption.key"]
    end
    subgraph db["Management database"]
        DEK["Data key per organization<br/>organization_keys"]
        SV["Secret values per environment<br/>secrets"]
    end
    KEK -- "wraps, AES-256-GCM" --> DEK
    DEK -- "encrypts, AES-256-GCM" --> SV
```

The KEK never goes to the database, so a dump of the database can't decrypt any value.

The Gateway reads these secrets through the `gravitee` secret provider. For how to create secrets, see [Manage environment secrets](manage-environment-secrets.md).

## Set the key encryption key on the Management API

To set the KEK, complete the following steps:

1. Generate a KEK:

    ```bash
    openssl rand -base64 32
    ```

2. In `gravitee.yml`, set the key:

    {% code title="gravitee.yml" %}
    ```yaml
    api:
      secrets:
        encryption:
          key: <base64 of 32 random bytes>
    ```
    {% endcode %}

    Or set the `GRAVITEE_API_SECRETS_ENCRYPTION_KEY` environment variable.
3. Give every Management API node the same value. Keep it apart from `api.properties.encryption.secret`.
4. Keep a copy of the KEK somewhere safe. If the KEK is lost, every stored secret is lost with it.

To read the KEK from a Kubernetes Secret, set the environment variable with `valueFrom.secretKeyRef`. Alternatively, point the key at a secret provider, such as `secret://kubernetes/<secret>:<key>`, and enable that provider with `secrets.kubernetes.enabled: true`. With the provider disabled, the reference isn't resolved. It's read as the key itself, which is invalid.

### What happens without a valid KEK

The Management API behaves as described in the following cases:

* **No KEK**. The Management API starts and logs a warning. Requests to create or update a secret fail.
* **Invalid KEK**. The Management API logs an error that names the problem and never the key. Secret calls fail the same way.
* **A KEK other than the one that wrapped an organization's data key**. The Management API logs an error at startup, and only that organization's secret calls fail. That node creates no new data key for any organization until every stored one matches its KEK.

{% hint style="warning" %}
The `DEBUG` level on the `org.mongodb.driver` logger writes whole commands and replies, including encrypted secret values, to the logs.
{% endhint %}

## Configure the Gateway

This section applies to a Gateway with a management database. For a Gateway that uses the `http` management repository, see [Hybrid Gateways](#hybrid-gateways).

To let the Gateway resolve Gravitee secrets, add the `gravitee` provider to the `api.secrets` section of the Gateway's `gravitee.yml`:

{% code title="gravitee.yml" %}
```yaml
api:
  secrets:
    # Key encryption key of the Management API. The gravitee provider uses it
    # unless its own configuration.encryption.key is set.
    encryption:
      key: <base64 of 32 random bytes>
    providers:
      - id: gravitee
        plugin: gravitee
        configuration:
          enabled: true
          # encryption:
          #   key: <base64 of 32 random bytes>   # defaults to api.secrets.encryption.key
```
{% endcode %}

Keep the provider `id` as `gravitee`. The provider reads a reference as `/gravitee/{key}:value?envId={envId}`. The secrets service refuses a reference whose `envId` isn't the environment of the API, and the provider reads the secret of that environment only.

{% hint style="warning" %}
Any Gateway that holds the KEK can decrypt the secrets of every environment. Give the KEK only to Gateways that serve environments allowed to read them.
{% endhint %}

## Hybrid Gateways

A Gateway that uses the `http` management repository, a hybrid Gateway, reads the decrypted value from the node that hosts the bridge server. The hybrid Gateway needs no KEK. In its `gravitee.yml`, set neither `api.secrets.encryption.key` nor the `encryption.key` of the `gravitee` provider entry:

{% code title="gravitee.yml" %}
```yaml
api:
  secrets:
    providers:
      - id: gravitee
        plugin: gravitee
        configuration:
          enabled: true
```
{% endcode %}

The node that hosts the bridge server decrypts the value, so it must hold the KEK. That node reads the KEK as follows:

* A Management API bridge server reads `api.secrets.encryption.key`.
* A Gateway bridge server, a Gateway with a management database, uses the `encryption.key` of its `gravitee` provider entry, or `api.secrets.encryption.key`.

The following diagram shows which nodes hold the KEK:

```mermaid
flowchart LR
    MAPI["Management API<br/>holds the KEK"] -- "writes encrypted values" --> DB[("Management database")]
    GW["Gateway with a management database<br/>holds the KEK"] -- "reads and decrypts" --> DB
    BS["Bridge server node<br/>holds the KEK"] -- "reads and decrypts" --> DB
    HGW["Hybrid Gateway<br/>management.type: http<br/>no KEK"] -- "asks for the value" --> BS
```

The bridge client must be version 10.1.0 or later, otherwise the provider reports that the bridge client doesn't serve secrets.

A Gateway with the `none` management repository has no secret store, and the provider can't read secrets.

## Verification

To verify the secret provider works as expected, follow these steps:

1. Create a secret with the Management API and note its `path`.
2. Reference that path in an API or a credential. In an API, use the path in a policy or endpoint field, for example:

    ```
    {#secrets.get('/gravitee/db-password:value?envId=DEFAULT')}
    ```

3. Deploy the API and send a request that uses the value.
