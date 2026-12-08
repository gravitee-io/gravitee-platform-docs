---
description: A plan is the service and access layer over a Kafka API in API Management 4.14, setting limits and validation. Learn the options.
metaLinks:
  alternates:
    - plans.md
---

# Native Kafka API plans

## Overview

A **plan** provides a service and access layer on top of your API that specifies access limits, subscription validation modes, and other configurations to tailor it to an application. To expose your Kafka API to internal or external consumers, it must have at least one plan. Gravitee offers the following types of plans for Kafka APIs:

* **Keyless.** For more information about the keyless plan, see [keyless.md](../secure-and-expose-apis/plans/keyless.md "mention").
* **API Key.** For more information about the API Key plan, see [api-key.md](../secure-and-expose-apis/plans/api-key.md "mention").
* **OAuth2.** For more information about the OAuth2 plan, see [oauth2.md](../secure-and-expose-apis/plans/oauth2.md "mention").
* **JWT.** For more information about the JWT plan, see [jwt.md](../secure-and-expose-apis/plans/jwt.md "mention").
* **mTLS.** For more information about the mTLS plan, see [mtls.md](../secure-and-expose-apis/plans/mtls.md "mention").

For Kafka APIs, these plans correspond directly to Kafka authentication methods:

<table><thead><tr><th width="201">Plan</th><th>Corresponding Kafka Authentication</th></tr></thead><tbody><tr><td>Keyless (public)</td><td>PLAINTEXT</td></tr><tr><td>API Key</td><td>The API key is used as the password, and the md5 hash of the API key is used as the username, as part of the SASL/SSL authentication method. By default, the client can use the SASL PLAIN, SCRAM-SHA-256, or SCRAM-SHA-512 mechanism. To change the accepted mechanisms, set <code>kafka.api-key.securityMechanisms</code> in <code>gravitee.yml</code>.</td></tr><tr><td>JWT</td><td>Equivalent to SASL/SSL with SASL OAUTHBEARER authentication, where the JWT is used as the OAuth token.</td></tr><tr><td>OAuth2</td><td>Equivalent to SASL/SSL with SASL OAUTHBEARER authentication.</td></tr><tr><td>mTLS</td><td>SSL/TLS with client certificate authentication. The Gateway must be configured with <code>kafka.ssl.clientAuth=required</code> to enforce client certificate authentication.</td></tr></tbody></table>

To authenticate users, each plan must include at least one security type. A security type is a policy that's integrated directly into a plan. Once a plan is created, the security type can't be changed. Also, your Kafka APIs can't have conflicting authentication. For example, if your Kafka API has the Keyless plan, you must have Keyless authentication. However, you can use policies to add additional security at the API or plan level.

{% hint style="warning" %}
You can't have multiple published plans with conflicting authentication. For example, you can't have a Keyless plan and a JWT plan for a Kafka API. However, you can have multiple plans with authentication for a Kafka API. For example, OAuth2 and JWT.

mTLS plans can't coexist with Keyless plans or authentication plans (OAuth2, JWT, API Key) in published state. Publishing an mTLS plan automatically closes all published Keyless and authentication plans. Publishing a Keyless or authentication plan automatically closes all published mTLS plans.
{% endhint %}

## Plan stages

A plan can exist in one of four stages:

* STAGING. This is the draft mode of a plan, where it can be configured but won't be accessible to users.
* PUBLISHED. API consumers can view a published plan on the Developer Portal. Once subscribed, they can use it to consume the API. A published plan can still be edited.
* DEPRECATED. A deprecated plan won't be available on the Developer Portal and API consumers won't be able to subscribe to it. This can't be undone. Existing subscriptions aren't impacted, giving current API consumers time to migrate without breaking their application.
* CLOSED. Once a plan is closed, all associated subscriptions are closed. API consumers subscribed to this plan won't be able to use the API. This can't be undone.

Depending on the stage it's in, a plan can be edited, published, deprecated, or closed. See [this](create-and-configure-kafka-apis/configure-kafka-apis/consumers.md#plans) documentation for specific instructions.

### Edit a plan

To edit a plan, click on the pencil icon:

<figure><img src="../.gitbook/assets/plan_edit.png" alt="The Plans tab with the PUBLISHED filter selected and the Edit the plan tooltip shown over the pencil icon for a keyless plan."><figcaption><p>Edit a plan</p></figcaption></figure>

### Publish a plan

To publish a plan, click on the icon of a cloud with an arrow:

<figure><img src="../.gitbook/assets/plan_publish.png" alt="The Plans tab with the STAGING filter selected and the Publish the plan tooltip shown over the upload icon for an OAuth2 plan."><figcaption><p>Publish a plan</p></figcaption></figure>

Once a plan has been published, it must be redeployed.

{% hint style="info" %}
When publishing an mTLS plan, all published Keyless and authentication plans are automatically closed. When publishing a Keyless or authentication plan, all published mTLS plans are automatically closed. The publish confirmation dialog lists plans that will be closed.
{% endhint %}

### Deprecate a plan

To deprecate a plan, click on the icon of a cloud with an 'x':

<figure><img src="../.gitbook/assets/plan_deprecate.png" alt="The Plans tab with the PUBLISHED filter selected and the Deprecate the plan tooltip shown over the cloud icon for a keyless plan."><figcaption><p>Deprecate a plan</p></figcaption></figure>

### Close a plan

To close a plan, click on the 'x' icon:

<figure><img src="../.gitbook/assets/plan_close.png" alt="The Plans tab with the STAGING filter selected and the Close the plan tooltip shown over the cross icon for an OAuth2 plan."><figcaption><p>Close a plan</p></figcaption></figure>

## When access changes take effect

The Gateway checks a client's plan and subscription when the client connects, and again each time the client re-authenticates. While a connection is open, the Gateway also re-checks it every 10 seconds by default, and closes it when:

* Its API key is revoked, expired, or deleted.
* Its subscription is closed, paused, or past its end date.

This applies to every plan that has a subscription: API Key, JWT, OAuth2, and mTLS. Keyless plans have no subscription, so their connections aren't re-checked. If the client reconnects, the Gateway refuses the new connection. A change takes effect once it reaches the Gateway, at the next synchronization of the API data, and then within the check interval.

To change the check interval, or to turn the check off, see [Close connections whose access is withdrawn](configure-the-kafka-client-and-gateway.md#close-connections-whose-access-is-withdrawn).

With a JWT or OAuth2 plan, the client also re-authenticates before its token expires, and at least once an hour. To change this limit, set `kafka.oauthbearer.maxTokenLifetime` in `gravitee.yml`, in milliseconds.

To cut off access straight away, redeploy the API. Redeploying closes every open connection to the API.

## Plan selection rules

Unlike with HTTP APIs, there is only ever one set of policies per plan. Once the plan is defined, you can add one set of policies on that plan, but you can only remove it or edit it. The plan is selected based on the credential defined by the client in their connection properties.

## Certificate validation errors

Certificate validation failures result in `MtlsPolicyException` with the following error keys:

| Error Key                    | Description                            |
| ---------------------------- | -------------------------------------- |
| `SSL_SESSION_REQUIRED`       | TLS session doesn't exist              |
| `CLIENT_CERTIFICATE_INVALID` | Peer certificates can't be extracted   |
| `CLIENT_CERTIFICATE_MISSING` | No certificates present in TLS session |
