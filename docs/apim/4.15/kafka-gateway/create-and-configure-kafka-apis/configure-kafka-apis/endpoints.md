---
description: Endpoints define the protocol and settings a Kafka API uses to reach its backend in API Management 4.14. Learn how to configure them.
---

# Configure native Kafka API endpoints

## Overview

Endpoints define the protocol and configuration settings the Gateway API uses to fetch data from or post data to the backend API. Native Kafka APIs can define multiple endpoints within an endpoint group, enabling pre-configured cluster alternatives for disaster recovery, migration, and regional routing scenarios. The **Endpoints** section lets you modify your Kafka endpoint group and Kafka endpoint.

<figure><img src="../../../.gitbook/assets/sample-kafka-api-endpoint.png" alt="The Endpoints page of a Kafka API, showing a default broker group with a single endpoint and an Edit button."><figcaption></figcaption></figure>

## Multi-tenant endpoint support

Multi-tenant endpoint support enables a single Kafka API definition to route traffic to different backend clusters based on the gateway's configured tenant identifier. This eliminates the need to duplicate API definitions across deployment zones (VPN, DMZ, cloud regions) while maintaining governance, analytics, and lifecycle operations in a single artifact. Platform administrators assign a tenant to each gateway node; the runtime automatically filters and activates only the endpoints tagged with that tenant.

### Tenant-based endpoint filtering

Each Kafka endpoint can be tagged with one or more tenant identifiers. At startup and during hot-reload, the gateway loads only endpoints whose tenant list is empty (shared) or contains the gateway's configured tenant. Endpoints that don't match are skipped entirely. Shared (untagged) endpoints are always included in the filtered set alongside tenant-specific endpoints. If all endpoints are tenant-specific and none match the gateway's tenant, the gateway can't route to the API. Connections fail in this scenario.

| Gateway Tenant                         | Endpoint Tenants             | Match Result                                  |
| -------------------------------------- | ---------------------------- | --------------------------------------------- |
| Not configured                         | Any value or empty           | Match (gateway participates in all endpoints) |
| Configured (for example, `"tenant-a"`) | `null` or `[]`               | Match (shared endpoint)                       |
| Configured (for example, `"tenant-b"`) | Contains `"tenant-b"`        | Match                                         |
| Configured (for example, `"tenant-c"`) | Doesn't contain `"tenant-c"` | No Match                                      |

### Endpoint selection

Only the first endpoint group is considered for tenant resolution. If there are multiple endpoint groups, the gateway uses the first group and applies the tenant mechanism if configured. Other groups are ignored.

### Shared endpoints

An endpoint with an empty or null tenant list is considered shared and always matches any gateway, regardless of the gateway's tenant configuration. Shared endpoints are always included in the filtered set, making them useful during gradual rollout or when legacy gateways haven't yet been assigned a tenant.

## Security protocols

Gravitee Kafka APIs support **PLAINTEXT**, **SASL\_PLAINTEXT**, **SASL\_SSL**, or **SSL** as the security protocol to connect to the Kafka cluster.

### SASL mechanisms

In addition to [Kafka's](https://kafka.apache.org/documentation/#security_overview) standard mechanisms, Gravitee supports:

* **NONE**: A stub mechanism that falls back to `PLAINTEXT` protocol.
* **AWS\_MSK\_IAM**: IAM authentication to Amazon MSK, configured with JAAS login context parameters.
* **OAUTHBEARER\_TOKEN**: A mechanism that defines a fixed token or a dynamic token from [Gravitee Expression Language](../../../gravitee-expression-language.md).
* **DELEGATE\_TO\_BROKER**: Authentication is delegated to the Kafka broker.

{% hint style="warning" %}
When you use `DELEGATE_TO_BROKER`, the supported mechanisms available to the client are `PLAIN`, `AWS_MSK_IAM`, `OAUTHBEARER`, `SCRAM-SHA-256`, and `SCRAM-SHA-512`. The `AWS_MSK_IAM` mechanism requires you to host the Kafka Gateway on AWS. Otherwise, authentication fails.
{% endhint %}

### OAUTHBEARER with DELEGATE\_TO\_BROKER

With `DELEGATE_TO_BROKER`, the client chooses the SASL mechanism. When it chooses `OAUTHBEARER`, the Gateway relays the client's token to the broker, as defined in [RFC 7628](https://datatracker.ietf.org/doc/html/rfc7628).

{% hint style="info" %}
Only the broker validates the token. The Gateway doesn't verify the token's signature, expiration, or audience, and it doesn't call an introspection endpoint.
{% endhint %}

#### Gateway principal

After the broker accepts the token, the Gateway names the connection's principal. This principal appears in logs, metrics, and analytics. It's also available in the [Gravitee Expression Language](../../../gravitee-expression-language.md) as `context.principal`, and policies such as Kafka ACL use it. The client's SASL extensions are available as `context.principal.saslExtensions`.

The following table shows the Gateway principal for each type of token:

| Token | Gateway principal |
| --- | --- |
| JWT | The principal claim of the token, which is `sub` by default. |
| JWT without the principal claim, or whose claim is empty or isn't a string | None. |
| Opaque token, with a SASL authorization ID (`authzid`) | The SASL authorization ID. |
| Opaque token, without a SASL authorization ID | None. |

If the broker accepts a token from which the Gateway can't name a principal, the connection is accepted without a Gateway principal. Rules that match a principal then don't apply to it.

If the broker reads its principal from a claim other than `sub`, set **OAUTHBEARER principal claim** to the value of the broker's `sasl.oauthbearer.sub.claim.name` property. In the JSON configuration, this setting is `principalClaimName`. The setting is on the `DELEGATE_TO_BROKER` mechanism, in the endpoint's security settings and in the connection settings of a Kafka cluster. The claim name can't contain whitespace.

{% hint style="warning" %}
A broker with a custom principal builder can give the client a principal that isn't the value of a claim. The Gateway principal then differs from the principal that the broker authorizes.
{% endhint %}

#### Refused tokens

When the broker refuses the token, the client receives `SASL_AUTHENTICATION_FAILED` with the status that the broker returns, for example `invalid_token`.

#### Example

The API has a Keyless plan, and its endpoint delegates authentication to a broker that reads its principals from the `azp` claim. For a broker that uses `sub`, omit `principalClaimName`.

The endpoint's security configuration:

```json
{
  "security": {
    "protocol": "SASL_SSL",
    "sasl": {
      "mechanism": {
        "type": "DELEGATE_TO_BROKER",
        "principalClaimName": "azp"
      }
    }
  }
}
```

The client's configuration:

```properties
security.protocol=SASL_SSL
sasl.mechanism=OAUTHBEARER
sasl.login.callback.handler.class=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginCallbackHandler
sasl.oauthbearer.token.endpoint.url=https://idp.example.com/oauth2/token
sasl.jaas.config=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required \
  clientId="<client-id>" \
  clientSecret="<client-secret>" \
  scope="<scope>";
```

A client that uses the Apache Kafka 4.0 client library or later also needs the token endpoint in the `org.apache.kafka.sasl.oauthbearer.allowed.urls` JVM system property.

### SCRAM-SHA-256 and SCRAM-SHA-512 with DELEGATE\_TO\_BROKER

With `DELEGATE_TO_BROKER`, a client that chooses `SCRAM-SHA-256` or `SCRAM-SHA-512` authenticates against the broker's own SCRAM credentials. The Gateway relays the exchange to the broker.

After the broker accepts the client, the Gateway principal is the SCRAM username. The Gateway sets it only after the broker accepts the client, and never after a refusal. Logs, metrics, analytics, `context.principal` in the [Gravitee Expression Language](../../../gravitee-expression-language.md), and policies such as Kafka ACL all use this principal.

When the broker refuses the client, the client receives the broker's authentication error.

### Re-authentication with DELEGATE\_TO\_BROKER

When the broker sets `connections.max.reauth.ms`, the Gateway relays each re-authentication of the client to the broker. This applies to every mechanism that `DELEGATE_TO_BROKER` supports.

* The Gateway principal doesn't change on re-authentication. The Gateway refuses a re-authentication that names another principal, even when the broker accepts it. The client receives `SASL_AUTHENTICATION_FAILED`, and the Gateway closes the connection.
* When the broker refuses a re-authentication, for example because the password changed or the user was deleted, the client receives the broker's error and the Gateway closes the connection. This is how a client whose credentials were revoked loses its open connection.

### Limits of DELEGATE\_TO\_BROKER on a Virtual Cluster

With `DELEGATE_TO_BROKER`, every Virtual Cluster supports only `PLAIN`, including a Virtual Cluster with one backend. It refuses any other mechanism, including `AWS_MSK_IAM`, `OAUTHBEARER`, `SCRAM-SHA-256`, and `SCRAM-SHA-512`, with `UNSUPPORTED_SASL_MECHANISM`.

## Prerequisites

Before configuring Kafka API endpoints with multi-tenant support, ensure the following:

* Gravitee API Management platform with Kafka gateway support
* Tenant objects created via the Management API or Console (organization-scoped)
* Gateway nodes configured with a tenant identifier (or left unconfigured to participate in all endpoints)
* At least one Kafka endpoint defined in the API's endpoint group

## Gateway configuration

### Tenant identifier

| Property | Description                                                                               | Example                                 |
| -------- | ----------------------------------------------------------------------------------------- | --------------------------------------- |
| `tenant` | Gateway tenant identifier used to filter endpoints. Omit to participate in all endpoints. | `"internal"`, `"external"`, `"eu-west"` |

The tenant value can be set via environment variable, system property, or `gravitee.yml`. Changing the tenant identifier refreshes the gateway's active endpoint set without requiring API redefinition.

## Create an endpoint group

When creating a Native Kafka API, the endpoint group type is automatically set to `native-kafka`. The load balancing algorithm field isn't displayed for Native Kafka APIs.

To create an endpoint group:

1. In the left sidebar, click **Endpoints**.
2. Click **Add endpoint group**.
3. Enter a **Name** for the endpoint group. The name can't contain `:` and must be unique across all endpoint groups and endpoints.
4. Click **Validate general information**.
5. Configure the endpoint group settings on the **Configuration** step.
6. Click **Create endpoint group**.

A default endpoint named `{groupName} default endpoint` is automatically created and inherits the group's configuration.

Validation requires the group to contain at least one endpoint. Endpoint names must be unique within the group.

## Edit the endpoint group

Gravitee assigns each Kafka API endpoint group the default name **Default Broker group.** To edit the endpoint group, complete the following steps:

1.  Click the **Edit** button with the pencil icon to edit the endpoint group.

    <figure><img src="../../../.gitbook/assets/edit-button-endpoint-group.png" alt="The Endpoints page with the Edit button on the default broker group highlighted."><figcaption></figcaption></figure>
2.  Select the **General** tab to change the name of your Kafka endpoint group.

    <figure><img src="../../../.gitbook/assets/kafka-gw-kafka-apis-configure-kafka-181.png" alt="The endpoint group editor with the General tab selected and highlighted, showing the group name field."><figcaption></figcaption></figure>
3.  Select the **Configuration** tab to edit the security settings of your Kafka endpoint group.

    <figure><img src="../../../.gitbook/assets/select-configuration-tab-endpoint-group.png" alt="The endpoint group editor with the Configuration tab selected and highlighted, showing the security protocol set to PLAINTEXT."><figcaption></figcaption></figure>
4.  Select one of the security protocols from the drop-down menu, and then configure the associated settings to define your Kafka authentication flow.

    <figure><img src="../../../.gitbook/assets/supported-endpoint-security-protocol.png" alt="The endpoint group Configuration tab with the security protocol dropdown open on PLAINTEXT, SASL_PLAINTEXT, SASL_SSL, and SSL."><figcaption></figcaption></figure>

* **PLAINTEXT:** No further security configuration is necessary.
* **SASL\_PLAINTEXT:** Choose NONE, AWS\_MSK\_IAM, GSSAPI, OAUTHBEARER, OAUTHBEARER\_TOKEN, PLAIN, SCRAM-SHA-256, SCRAM-SHA-512, or DELEGATE\_TO\_BROKER.
  * **NONE:** No additional security configuration required.
  * **AWS\_MSK\_IAM:** Enter the JAAS login context parameters.
  * **GSSAPI:** Enter the JAAS login context parameters.
  * **OAUTHBEARER:** Enter the OAuth token URL, client ID, client secret, and the scopes to request when issuing a new token.
  * **OAUTHBEARER\_TOKEN:** Provide your custom token value.
  * **PLAIN:** Enter the username and password to connect to the broker.
  * **SCRAM-SHA-256:** Enter the username and password to connect to the broker.
  * **SCRAM-SHA-512:** Enter the username and password to connect to the broker.
  * **DELEGATE\_TO\_BROKER:** No additional security configuration required.
* **SSL:** Turn **Verify Host** on or off, and then use the drop-down menu to configure a truststore type.
  * **None**
  * **JKS with content:** Enter binary content as base64 and the truststore password.
  * **JKS with path:** Enter the truststore file path and password.
  * **PKCS#12 / PFX with content:** Enter binary content as base64 and the truststore password.
  * **PKCS#12 / PFX with path:** Enter the truststore file path and password.
  * **PEM with content:** Enter binary content as base64. No truststore password is needed: PEM doesn't support one.
  * **PEM with path:** Enter the truststore file path. No truststore password is needed: PEM doesn't support one.

  With **Verify Host** on, the default, the certificate of each broker must name the address that the Gateway reaches it at, through a subject alternative name or a matching wildcard. This covers the bootstrap servers and every broker address that the Kafka cluster advertises. Otherwise, the Gateway refuses the connection and logs `TLS handshake with broker <host>:<port> failed`. **Trust all** skips the check.
* **SASL\_SSL:** Configure both SASL authentication and SSL encryption, choose a **SASL** mechanism from the options listed under **SASL\_PLAINTEXT**, and then configure **SSL** settings as described in the **SSL** section.

### Bound the gateway's own metadata requests

{% hint style="info" %}
Available from APIM 4.13.2.
{% endhint %}

After it authenticates to the brokers on a new client connection, the gateway sends its own request for the metadata of every topic. The brokers answer it with one authorization check per topic. By default, every new client connection sends that request. On the **Configuration** tab of the endpoint group, **Backend metadata max age (seconds)** lets each gateway instance reuse its last request to the brokers of the group instead. The same field is on the **Configuration** step when you create an endpoint group.

Set a value when the brokers hold many topics and many clients connect to them, or reconnect at once after a gateway restart. `30` is a good starting value.

<figure><img src="../../../.gitbook/assets/kafka-endpoint-group-backend-metadata-max-age.png" alt="The Configuration tab of a native Kafka endpoint group, with the security protocol set to PLAINTEXT and Backend metadata max age (seconds) set to 30."><figcaption></figcaption></figure>

* Leave the field empty to apply the gateway-wide default. That default is `0` unless the gateway configuration sets another value. See [Set the default backend metadata max age](../../configure-the-kafka-client-and-gateway.md#set-the-default-backend-metadata-max-age).
* Enter `0` to send the request on every new client connection, as before.
* Enter a whole number of seconds from `1` to `3600` to send it at most about once per that many seconds, per gateway instance and API, whatever the number of clients.

With a value above `0`, the following also applies:

* A topic that a gateway instance hasn't seen yet is looked up on the brokers the first time a client fetches from it. The lookup uses the security settings of the endpoint group. With `DELEGATE_TO_BROKER`, it replays the client's `PLAIN` credentials, otherwise it runs on the client's own connection. The client's request waits for the lookup, for at most 3 seconds.
* Gateway instances that share a distributed cache, Hazelcast or Redis, share the topics they learn. See [Cache](../../../prepare-a-production-environment/cache.md).
* With `DELEGATE_TO_BROKER`, the clients of each account share one request. The lookup replays the client's `PLAIN` credentials. For the other mechanisms, it runs on the client's own connection to the broker.

An endpoint that doesn't inherit the configuration of its group uses the value set on its own **Configuration** tab, or the value of its group when it sets none. Deploy the API for a change to take effect.

## Edit the endpoint

Gravitee automatically assigns your Kafka API endpoint the name **Default Broker**. The Console endpoint table includes a **Tenants** column displaying comma-separated tenant names for each endpoint. The column is hidden if no endpoint in the group has tenants configured.

1.  Click the pencil icon under **ACTIONS** to edit the endpoint.

    <figure><img src="../../../.gitbook/assets/actions-edit-icon-button.png" alt=""><figcaption></figcaption></figure>
2.  Select the **General** tab to edit your endpoint name and the list of bootstrap servers.

    <figure><img src="../../../.gitbook/assets/select-the-general-tab.png" alt="The endpoint editor with the General tab highlighted, showing the endpoint name and a bootstrap servers field."><figcaption></figcaption></figure>
3.  By default, endpoints inherit configuration settings from their endpoint group. To override these settings, select the **Configuration** tab and configure custom security settings.

    <figure><img src="../../../.gitbook/assets/ovveride-endpoints-configuration.png" alt="The endpoint editor with the Configuration tab highlighted and Inherit configuration from the endpoint group switched on, leaving the security protocol read-only."><figcaption></figcaption></figure>
4. To assign tenant tags to the endpoint, select one or more tenants from the **Tenants** multi-select dropdown. The endpoint configuration form exposes a multi-select **Tenants** field populated from the organization's tenant list, with tenant descriptions shown as tooltips. Leave the tenant list empty to create a shared endpoint that matches any gateway.

## Reorder endpoints

To change the active endpoint, reorder endpoints in the group by dragging them in the Console. The first endpoint in the list becomes the active endpoint. Deploying this change triggers a graceful shutdown of existing connections for the API on the gateways, allowing Kafka clients to retry and reconnect to the newly selected endpoint.

{% hint style="warning" %}
Reordering is disabled in read-only mode and while a reordering operation is in progress.
{% endhint %}

## Console display

The Console displays endpoint groups and endpoints with the following columns:

| Column            | Description                                                                    | Displayed for                                      |
| ----------------- | ------------------------------------------------------------------------------ | -------------------------------------------------- |
| Drag icon         | Drag handle for reordering                                                     | All endpoints                                      |
| Name              | Endpoint name with **Default** badge for the first endpoint in the first group | All endpoints                                      |
| Bootstrap Servers | Kafka bootstrap servers from the endpoint configuration                        | Native Kafka endpoints                             |
| Security Protocol | Security protocol badge with tooltip indicating inheritance or override        | Native Kafka endpoints with security configuration |
| Actions           | Overflow menu (Rename, Duplicate, Delete)                                      | All endpoints                                      |

{% hint style="info" %}
The weight column isn't displayed for Native Kafka APIs.
{% endhint %}

The **Options** column is hidden if no endpoints in the group have configured options.

Security protocol badges display tooltips:

* **Inherited**: "Security protocol inherited from group configuration"
* **Override**: "Security protocol override by endpoint configuration"

## Example endpoint group configuration

The following example demonstrates a Kafka API endpoint group with tenant-specific endpoints and a shared fallback:

```json
{
  "endpointGroups": [
    {
      "name": "outbound-kafka",
      "type": "native-kafka",
      "endpoints": [
        {
          "name": "internal-cluster",
          "type": "native-kafka",
          "tenants": ["internal"],
          "configuration": {
            "bootstrapServers": "kafka-internal.local:9092"
          }
        },
        {
          "name": "external-cluster",
          "type": "native-kafka",
          "tenants": ["external"],
          "configuration": {
            "bootstrapServers": "kafka-external.cloud:9092"
          }
        },
        {
          "name": "shared-fallback",
          "type": "native-kafka",
          "tenants": [],
          "configuration": {
            "bootstrapServers": "kafka-shared.local:9092"
          }
        }
      ]
    }
  ]
}
```

## Restrictions

* If all endpoints are tenant-specific and none match the gateway's tenant, the gateway can't route to the API. Include at least one shared (untagged) endpoint to ensure the API remains accessible to all gateways.
* Only the first endpoint group is considered for tenant resolution. Additional endpoint groups are ignored.
* Tenant filtering applies at gateway startup and hot-reload. Changing an endpoint's tenant tags requires redeploying the API or triggering a sync.
* Tenant identifiers are case-sensitive and must match exactly between the gateway configuration and endpoint tags.
* Tenant objects must be created in the organization before they can be assigned to endpoints.
