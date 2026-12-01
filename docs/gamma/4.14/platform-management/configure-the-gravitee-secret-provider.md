---
hidden: false
noIndex: false
description: >-
  Configure the Gravitee secret provider so the Management API encrypts
  environment secrets and the Gateway reads them. Follow the steps to set both.
---

# Configure the Gravitee secret provider

Environment secrets are encrypted before Gravitee stores them. Each organization gets its own random data key, and secret values are encrypted with AES-256-GCM under that key. The data key is stored in the database, wrapped by a key encryption key (KEK) that never goes to the database. A database dump without the KEK can't decrypt any value.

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

A Gateway that uses the `http` management repository, a hybrid Gateway, reads the value from the node that hosts the bridge server instead of decrypting it itself. The bridge client must be version 10.1.0 or later, otherwise the provider reports that the bridge client doesn't serve secrets.

A Gateway with the `none` management repository has no secret store, and the provider can't read secrets.

## Verification

To verify the secret provider works as expected, follow these steps:

1. Create a secret with the Management API and note its `path`.
2. Reference that path in an API or a credential.
3. Deploy the API and send a request that uses the value.
