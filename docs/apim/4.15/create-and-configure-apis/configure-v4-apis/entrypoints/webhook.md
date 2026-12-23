---
description: Declare the webhook identifier to use the Webhook entrypoint on a v4 API Management 4.15 API. Follow the steps to configure it.
metaLinks:
  alternates:
    - webhook.md
---

# Webhook

## Entrypoint identifier <a href="#user-content-plugin-identifier" id="user-content-plugin-identifier"></a>

To use the plugin, declare the `webhook` identifier while configuring your API entrypoint.

## Entrypoint Configuration

If you chose **Webhook** as an entrypoint, you can modify the following configuration parameters.

1. Choose whether to interrupt message consumption if the request to the callback URL ends with a 5xx error.
2. Choose whether to interrupt message consumption if the request to the callback URL ends with an exception.
3. Define the maximum time, in milliseconds, to connect to the webhook.
4. Define the maximum time, in milliseconds, allotted for the webhook to complete the request (including response).
5. Define the maximum time, in milliseconds, a connection will stay in the pool without being used. Once this time has elapsed, the unused connection will be closed, freeing the associated resources.
6. Use the drop-down menu to select a proxy option: **No proxy**, **Use proxy configured at system level**, or **Use proxy for client connections**.
   * If you chose **Use proxy for client connections**, define the following:
     * **Proxy type:** Choose between HTTP, SOCKS4 and SOCKS5.
     * **Proxy host:** Enter your proxy host in the text field.
     * **Proxy port:** Enter your proxy port in the text field.
     * (Optional) **Proxy username:** Enter your proxy username in the text field.
     * (Optional) **Proxy password:** Enter your proxy password in the text field.

When you create the webhook entrypoint, the following configuration is added to the API definition:

```json
{
            "type": "webhook",
            "qos": "AUTO",
            "dlq": {
              "endpoint": "dlq-mocked default endpoint"
            },
            "configuration": {
              "interruptConsumptionOnServerError": true,
              "proxy": {
                "useSystemProxy": false,
                "enabled": false
              },
              "http": {
                "readTimeout": 10000,
                "idleTimeout": 60000,
                "connectTimeout": 3000,
                "maxConcurrentConnections": 5
              },
              "interruptConsumptionOnException": true
            }
          }
```

### Quality of Service <a href="#user-content-quality-of-service" id="user-content-quality-of-service"></a>

The Advanced version of the webhook plugin offers improved QoS. In the Console, use the drop-down menu to choose between the available options. QoS compatibility is detailed [here](../quality-of-service.md).

<table><thead><tr><th width="169.99999999999997">QoS</th><th width="138">Delivery</th><th>Description</th></tr></thead><tbody><tr><td>None</td><td>Unwarranted</td><td>Performance matters over delivery guarantee</td></tr><tr><td>Auto</td><td>0 or n</td><td>Performance matters over delivery guarantee</td></tr><tr><td>At-Most-Once</td><td>0 or 1</td><td>Delivery guarantee matters over performance</td></tr><tr><td>At-Least-Once</td><td>1 or n</td><td>Delivery guarantee matters over performance</td></tr></tbody></table>

### Compatibility matrix <a href="#user-content-description" id="user-content-description"></a>

| Plugin version | APIM version |
| -------------- | ------------ |
| 1.x            | 3.21.x       |
| 2.x            | 4.0 to 4.3   |
| 3.x            | 4.4 and 4.5  |
| 4.x            | 4.6 to 4.8   |
| 5.x            | 4.9.x        |
| 6.x            | 4.10.x       |
| 7.x            | 4.11.x       |
| 8.x            | 4.12.x and 4.13.x |

#### HTTP options <a href="#user-content-http-options" id="user-content-http-options"></a>

The underlying HTTP client that performs the calls to the webhook URL can be tuned with the following parameters.

<table><thead><tr><th width="173">Attributes</th><th width="94">Default</th><th width="121">Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>connectTimeout</td><td>3000</td><td>Yes</td><td>Maximum time to connect to the backend in milliseconds.</td></tr><tr><td>readTimeout</td><td>10000</td><td>Yes</td><td>Maximum time given to the backend to complete the request (including response) in milliseconds.</td></tr><tr><td>idleTimeout</td><td>60000</td><td>Yes</td><td>Maximum time a connection will stay in the pool without being used in milliseconds. Once the timeout has elapsed, the unused connection will be closed, freeing the associated resources.</td></tr><tr><td>maxConcurrentConnections</td><td>5</td><td>Yes</td><td>Maximum pool size for connections. This represents the maximum number of concurrent requests. Max value is 20. Value is automatically set to 1 when using QoS AT_LEAST_ONCE or AT_MOST_ONCE to ensure message delivery.</td></tr></tbody></table>

#### Dead Letter Queue <a href="#user-content-secured-callbacks" id="user-content-secured-callbacks"></a>

Dead Letter Queue (DLQ) is the ability to push undelivered messages to an external storage. When configuring DLQ with webhook, you can redirect all messages rejected by the Webhook to another location, such as a Kafka topic.

By default, without DLQ, any error returned by the webhook will stop message consumption.

* **To configure DLQ in the Console:** toggle **Dead Letter Queue** ON to define an external storage where each unsuccessfully pushed message will be stored and configure a replay strategy. Use the drop-down menu to select a pre-existing and supported endpoint or endpoint group to use for the DLQ.
*   **To enable DLQ via the API definition:** declare another endpoint that will be used to configure the DLQ object in the webhook entrypoint definition:

    ```json
    {
        "type": "webhook",
        "dlq": {
            "endpoint": "dlq-endpoint"
        },
        "configuration": {}
    }
    ```

    The endpoint used for the DLQ:

    * Must support `PUBLISH` mode
    * Should be based on a broker capable of persisting messages, e.g., Kafka

Once configured and deployed, any message rejected by the webhook with a 4xx error response will be automatically sent to the DLQ endpoint and message consumption will resume.

#### Secured callbacks

When you create a subscription, you can provide security information. These are the security types that are supported:&#x20;

* Basic
* Token (JWT)
* OAuth2

#### Dynamic callback path

By default, every message of a subscription is pushed to the same **Callback URL**. To route each message to a different path, set the optional **Dynamic callback path** on the subscription. The gateway evaluates it for each message and appends the result to the callback URL.

The dynamic callback path supports [Gravitee Expression Language](../../../gravitee-expression-language.md) with the message context, so the path can be built from the message content, headers, or attributes. For example:

| Dynamic callback path | Message | Resulting call |
| --------------------- | ------- | -------------- |
| `/process-{#message.attributes['id']}` | Attribute `id` = `42` | `https://myapp.example.com/webhooks/process-42` |
| `/orders/{#message.headers['order-id'][0]}` | Header `order-id` = `A-17` | `https://myapp.example.com/webhooks/orders/A-17` |
| `/process/{#jsonPath(#message.content, '$.id')}` | Content `{"id": "123"}` | `https://myapp.example.com/webhooks/process/123` |

When you create the subscription through the Management API v2, set `callbackUrlPath` next to `callbackUrl` in `consumerConfiguration.entrypointConfiguration`:

```json
{
  "consumerConfiguration": {
    "entrypointId": "webhook",
    "entrypointConfiguration": {
      "callbackUrl": "https://myapp.example.com/webhooks",
      "callbackUrlPath": "/process-{#message.attributes['id']}"
    }
  }
}
```

The dynamic callback path follows these rules:

* Only the path changes. The scheme, host, and port of the callback URL stay the same for every message. The expression cannot change the host: if it evaluates to a full URL, such as `http://other-host:1234/x`, that URL is appended as a path.
* Path segments are joined with a single `/`, whether or not the callback URL ends with `/` or the evaluated path starts with `/`.
* A query string on the callback URL is kept and placed after the appended path. If the evaluated path has its own query string, both are merged. For example, `https://myapp.example.com/webhooks?token=abc` with `/process-42?retry=1` calls `https://myapp.example.com/webhooks/process-42?token=abc&retry=1`.
* If the expression evaluates to null or an empty string, the message is sent to the callback URL unchanged.
* If the expression fails to evaluate, the message is not sent to the webhook. It is sent to the Dead Letter Queue when one is configured. Without a Dead Letter Queue, the subscription stops consuming messages.

{% hint style="info" %}
When you use an expression in the dynamic callback path, configure a [Dead Letter Queue](#dead-letter-queue) so that a message whose expression fails does not stop the subscription.
{% endhint %}

#### Validity condition

{% hint style="info" %}
The validity condition needs APIM 4.15 or later.
{% endhint %}

A message can stop being worth delivering while the gateway retries it, for example a payment instruction that is only valid on its value date. To stop delivering such a message, set the optional **Validity condition** on the subscription's retry settings. It's a [Gravitee Expression Language](../../../gravitee-expression-language.md) condition: while it's `true`, delivery continues as usual. As soon as it's `false`, the message is discarded.

A discarded message is acknowledged and never sent to the Dead Letter Queue, and it never stops the subscription. The subscription moves on to the next message. With QoS **At-Least-Once** or **At-Most-Once**, the next message is released at once, without waiting for the retry delay.

If the condition is empty, every message is delivered as before. The condition applies with every retry option, including **No Retry**.

When you create the subscription through the Management API v2, set `validityCondition` in `retry`, in `consumerConfiguration.entrypointConfiguration`:

```json
{
  "consumerConfiguration": {
    "entrypointId": "webhook",
    "entrypointConfiguration": {
      "callbackUrl": "https://myapp.example.com/webhooks",
      "retry": {
        "retryOption": "Retry On Fail",
        "retryStrategy": "LINEAR",
        "maxAttempts": 10,
        "initialDelaySeconds": 60,
        "maxDelaySeconds": 600,
        "validityCondition": "{T(java.time.temporal.ChronoUnit).MINUTES.between(T(java.time.ZonedDateTime).parse(#jsonPath(#message.content, '$.CreatedAt')), T(java.time.ZonedDateTime).now()) < 1440}"
      }
    }
  }
}
```

##### When the condition is checked

The gateway checks the condition at the following points:

1. Before the first attempt, and before authentication. An expired message never requests a token.
2. Right after an attempt fails, whatever the failure: any non-`2xx` status, including `401`, a connection error, or a timeout.
3. After the retry delay, right before the next attempt.

A malformed message, whose callback request can't be built, isn't checked. It goes to the Dead Letter Queue or fails, as before.

##### Delivery outcomes

The following table shows what happens to the message and the subscription for each delivery outcome:

| Outcome | Message acknowledged | Dead Letter Queue | Subscription |
| ------- | -------------------- | ----------------- | ------------ |
| Delivered | Yes | No | Continues |
| Discarded | Yes | Never | Continues with the next message, and is never interrupted |
| Failed, with a Dead Letter Queue | Yes, once published to the Dead Letter Queue | Yes | Continues |
| Failed, without a Dead Letter Queue | No | - | The delivery stream ends in error |
| Interrupted | No | No | Stops, per `interruptConsumptionOnServerError` or `interruptConsumptionOnException` |
| Authentication failure | No | No | The delivery stream ends in error. An expired message is discarded before it authenticates |

##### What the condition can read

As with the dynamic callback path, the condition can read `#message` and the Expression Language functions, such as `#jsonPath`. `#api`, `#properties`, `#dictionaries`, `#context`, `#request`, and the other gateway variables aren't available.

If the condition can't be evaluated, for example because it reads an unknown variable or doesn't return a boolean, the message is treated as valid for that evaluation and the error is logged. Each subscription writes a `WARN` line on its first error, and then at most once a minute and when the subscription stops. The line gives the number of errors and the error of the last message.

##### Examples

* Same business day in Zurich, from a `ValueDate` field of the JSON payload:

    ```text
    {#jsonPath(#message.content, '$.ValueDate') == T(java.time.LocalDate).now(T(java.time.ZonedDateTime).parse('2000-01-01T00:00+01:00[Europe/Zurich]').getZone()).toString()}
    ```
* Less than 24 hours old, from an ISO-8601 timestamp with an offset in the `CreatedAt` field of the payload:

    ```text
    {T(java.time.temporal.ChronoUnit).MINUTES.between(T(java.time.ZonedDateTime).parse(#jsonPath(#message.content, '$.CreatedAt')), T(java.time.ZonedDateTime).now()) < 1440}
    ```
* Less than 24 hours since the message was published. For a Kafka endpoint, `sourceTimestamp` is the record timestamp. For other endpoints, it's the time the gateway received the message:

    ```text
    {T(System).currentTimeMillis() - #message.metadata['sourceTimestamp'] < 86400000}
    ```

{% hint style="warning" %}
* `LocalDate.now()` without a zone uses the gateway's time zone, which is often UTC in containers. Name the zone, as the first example does.
* A JSON path that doesn't exist returns null. Compared with `==`, as in the first example, null isn't equal, so the condition is `false` and every message is discarded. A discarded message can't be recovered. Passed to a method, as in the second example, null makes the evaluation fail, so the message is treated as valid and the error is logged.
* `isAfter`, `isBefore`, and `compareTo` on `ZonedDateTime` aren't allowed in the Expression Language. Use `ChronoUnit.between` instead.
{% endhint %}

##### Find discarded messages

Discards are visible even when webhook logging is off. Each subscription writes an `INFO` line on its first discard, and then at most once a minute and when the subscription stops:

```text
Webhook validity condition discarded {count} message(s) in the last {window}s: apiId={apiId}, subscriptionId={subscriptionId}
```

The logger is `com.graviteesource.entrypoint.webhook.WebhookEntrypointConnector`. A count that keeps growing while the callback receives nothing means that the condition is always `false`.

With webhook logging on, the log entry of a discarded message is marked as discarded and isn't sent to the Dead Letter Queue. Its last timeline entry, `Discarded: validity condition is false`, has a status of `0` and the number of the attempt that wasn't sent, and it isn't counted as a retry.

#### Retry condition

{% hint style="info" %}
The retry condition needs APIM 4.15 or later.
{% endhint %}

By default, a `5xx` response is retried, and every other status is final, namely `1xx`, `3xx`, and `4xx` other than `401`. With a final status, the message goes to the Dead Letter Queue, or fails. To choose which responses are worth retrying, set the optional **Retry condition** on the subscription's retry settings. It's a [Gravitee Expression Language](../../../gravitee-expression-language.md) condition: `true` retries the attempt, and `false` makes it final. For example, a callback service that answers `404` while it's being redeployed doesn't lose messages with the following condition:

```text
{#webhookResponse.status >= 500 or #webhookResponse.status == 404}
```

When you create the subscription through the Management API v2, set `retryCondition` in `retry`, in `consumerConfiguration.entrypointConfiguration`:

```json
{
  "consumerConfiguration": {
    "entrypointId": "webhook",
    "entrypointConfiguration": {
      "callbackUrl": "https://myapp.example.com/webhooks",
      "retry": {
        "retryOption": "Retry On Fail",
        "retryStrategy": "EXPONENTIAL",
        "maxAttempts": 5,
        "initialDelaySeconds": 5,
        "maxDelaySeconds": 120,
        "retryCondition": "{#webhookResponse.status >= 500 or #webhookResponse.status == 404}"
      }
    }
  }
}
```

##### When the retry condition is evaluated

The retry condition is evaluated according to the following rules:

* After each attempt that ends with a status other than `2xx` and `401`, after the [validity condition](#validity-condition).
* It isn't evaluated for connection errors and timeouts, which are always retried, for `401`, or with **No Retry**. The default rule applies.
* If it's empty, the default rule applies.

##### What the retry condition can read

The condition can read `#message`, `#webhookResponse.status` as an integer, and `#webhookResponse.headers`, which maps each header name to its list of values, with a case-insensitive lookup. For example, `#webhookResponse.headers['Retry-After'][0]`. It can also use the Expression Language functions. The response body isn't available.

If the condition can't be evaluated, or doesn't return a boolean, the default rule applies to that attempt and the error is logged. Each subscription writes a `WARN` line on its first error, and then at most once a minute and when the subscription stops.

##### Outcomes

The outcome depends on the status, not on the condition. When no attempt is left, or the condition is `false`, the following outcomes apply:

* Any status other than `5xx` ends as failed: the message goes to the Dead Letter Queue when one is configured. It never stops the subscription through `interruptConsumptionOnServerError` or `interruptConsumptionOnException`, even when the condition made it retryable.
* A `5xx` ends as an exhausted `5xx` does without a condition.

{% hint style="warning" %}
A retry condition that's `false` on a `5xx` stops the subscription when `interruptConsumptionOnServerError` is on, which is the default.
{% endhint %}

With webhook logging on, the timeline entry of each attempt that the condition decided says `Retried: retry condition is true` or `Not retried: retry condition is false`. It says `Retryable, no attempts left` when the condition made the attempt retryable but no attempt was left.
