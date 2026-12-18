---
description: Release notes for Gravitee API Management 4.15.
---

# APIM 4.15

## Highlights

* The Kafka Gateway delegates `OAUTHBEARER`, `SCRAM-SHA-256`, and `SCRAM-SHA-512` client authentication to the broker, with `DELEGATE_TO_BROKER`. See [SASL mechanisms](../../kafka-gateway/create-and-configure-kafka-apis/configure-kafka-apis/endpoints.md#sasl-mechanisms).
* With `DELEGATE_TO_BROKER`, the new `kafka.delegateHandshakeTimeout` Gateway setting bounds how long the SASL handshake relayed to the broker may take. See [Set the delegate handshake timeout](../../kafka-gateway/configure-the-kafka-client-and-gateway.md#set-the-delegate-handshake-timeout).
* With `DELEGATE_TO_BROKER`, an `AWS_MSK_IAM` client on a Virtual Cluster is now refused at the handshake with `UNSUPPORTED_SASL_MECHANISM`, instead of failing unpredictably.
* With `DELEGATE_TO_BROKER`, the refusals that the Gateway writes during authentication now use the response type of the request they answer, so clients can decode them.
