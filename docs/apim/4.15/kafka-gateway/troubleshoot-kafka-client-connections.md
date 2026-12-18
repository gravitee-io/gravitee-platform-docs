---
description: Find why a Kafka client can't connect, produce, or consume through the Kafka Gateway, from the error the client receives and the Gateway log.
---

# Troubleshoot Kafka client connections

## Overview

When a Kafka client can't connect, produce, or consume through the Kafka Gateway, check two things. The error code that the client receives and the warnings in the Gateway log show where the connection failed. This page lists failures by what you see.

## Read the Gateway log

The start of these Gateway warnings says what failed, and the rest of the message gives the cause:

| Warning starts with | What failed |
| --- | --- |
| `Client authentication failed:` | The Gateway couldn't authenticate the client. |
| `Upstream broker authentication failed:` | The broker rejected the credentials in the endpoint's security configuration. |
| `Upstream broker SASL authentication failed:` | The endpoint delegates authentication to the broker, and authentication with the client's SASL credentials failed. |
| `Upstream broker failure:` | The Gateway couldn't connect to the broker. |
| `No Kafka endpoint for request:` | No endpoint of the API can take the connection on this Gateway. |
| `No Kafka acceptor found for SNI` | The Gateway can't match the connection to a Kafka API. |
| `Client below the protocol floor, closing the connection:` | The client sent a request at a protocol version that the Gateway no longer supports. |

Some failures don't log a warning. The following sections list them with what you see instead.

## The client can't connect

These failures stop the client from connecting.

| What you see | Cause | What to do |
| --- | --- | --- |
| The client gets no answer from the Gateway, and the Gateway logs `No Kafka acceptor found for SNI <host> and serverId <id>`. | The Gateway can't match the connection to a Kafka API deployed on it. With host-based routing, the host name that the client connects to belongs to no API. With port-based routing, the port belongs to no API. | Check the host names, or the ports, that the client connects to: the bootstrap server, and the broker host names that the Gateway advertises. See [Bootstrap server domain](configure-the-kafka-client-and-gateway.md#bootstrap-server-domain) and [Configure Kafka Port Routing (Gateway and Console)](configuring-kafka-port-routing-gateway-and-console.md). |
| The connection closes, and the Gateway logs `Client IP <ip> is not allowed to access the API`. | The Native IP Filtering policy refused the client's IP address. | Check the IP addresses in the policy. |
| The connection closes, and the Gateway logs `Upstream broker failure: <cause>`. | The Gateway couldn't connect to the broker: the connection was refused, the broker host didn't resolve or was unreachable, or the connection timed out. The Gateway connects to the broker for every client connection, including the first one. | Check the bootstrap servers of the API's endpoint, and that the Gateway can reach the brokers on the network. |
| The connection closes, and the Gateway logs `No Kafka endpoint for request: <cause>`. | No endpoint of the API can serve this Gateway, for example because no endpoint matches the Gateway's tenant. | Check the tenants of the API's endpoints. See [Multi-tenant endpoint support](create-and-configure-kafka-apis/configure-kafka-apis/endpoints.md#multi-tenant-endpoint-support). |
| The connection closes without an answer, and the Gateway logs `Client below the protocol floor, closing the connection:`, followed by the request and its version. | The client sent a request at a version that the Kafka 4.x protocol baseline dropped, such as a produce request below version 3. The warning names the client ID and the client software that the client declared. It's logged at most once a minute for each API, and names the latest client refused. A consumer below the floor can report no error and receive no records. | Upgrade the client. See [Oldest supported clients](README.md#oldest-supported-clients). |
| The connection closes without an answer, and the Gateway logs `Client above the served version, closing the connection:`, followed by the request and its version. | The client sent a request at a version above the versions that the Gateway serves, without negotiating it, for example because its version is fixed in its configuration. | Let the client negotiate its versions, or lower the version that it's set to. |
| The clients of a Virtual Cluster can't connect, and the Gateway logs an error that starts with `Backend '<name>' serves Metadata only up to v<version>`. | The backend runs a Kafka version earlier than 2.8, or it's Azure Event Hubs. | Upgrade the backend to Kafka 2.8 or later, or remove it from the Virtual Cluster. See [Tested brokers and clients](README.md#tested-brokers-and-clients). |

## Authentication fails

These failures happen while the client authenticates, and they end the connection.

| What you see | Cause | What to do |
| --- | --- | --- |
| The client receives an authentication error, and the Gateway logs `Client authentication failed: <cause>`. | None of the API's plans accepted the client's credentials. | Check that the client uses the credentials of a plan that its application subscribes to. See [Native Kafka API plans](plans.md). |
| The Gateway logs `Client authentication failed: <cause>`, and the cause is a timeout. | While the client authenticated, the broker took more than 10 seconds to answer the Gateway. | Check the broker's response time, and that the Gateway can reach the broker. |
| The Gateway logs `Unable to execute the security chain`. | Checking the client's credentials against the API's plans failed, or took more than 20 seconds. | Check the security configuration of the plan, and the response time of any server that it uses to check credentials. |
| The client receives `UNSUPPORTED_SASL_MECHANISM`, and the endpoint doesn't delegate authentication to the broker. | No plan of the API accepts the client's SASL mechanism. OAuth2 and JWT plans accept `OAUTHBEARER`. By default, API Key plans accept `PLAIN`, `SCRAM-SHA-256`, and `SCRAM-SHA-512`. | Set the client's SASL mechanism to one that a plan of the API accepts. |
| The client receives `UNSUPPORTED_SASL_MECHANISM` with the list of mechanisms that the Gateway accepts, and the Gateway logs `Client authentication failed: Unsupported SASL mechanism for delegate to broker authentication: <mechanism>`. | The endpoint delegates authentication to the broker, which works with the `PLAIN`, `AWS_MSK_IAM`, `OAUTHBEARER`, `SCRAM-SHA-256`, and `SCRAM-SHA-512` mechanisms only. | Set the client's SASL mechanism to one of these. See [SASL mechanisms](create-and-configure-kafka-apis/configure-kafka-apis/endpoints.md#sasl-mechanisms). |
| The client receives `UNSUPPORTED_SASL_MECHANISM`, and the Gateway logs `Client authentication failed: Unsupported SASL mechanism on a virtual cluster: <mechanism>`. | The API is a Virtual Cluster, and it delegates authentication to the brokers, which works with the `PLAIN` mechanism only. This includes a Virtual Cluster with one backend. | Set the client's SASL mechanism to `PLAIN`. |
| The client receives `ILLEGAL_SASL_STATE`. | The endpoint delegates authentication to the broker, and the client sent a `SaslAuthenticate` request before a `SaslHandshake` request. | Configure the client to authenticate with SASL. |
| The client gets no answer and the connection closes, and the Gateway logs `Client authentication failed: Request <request type> received before the client authenticated`. | The endpoint delegates authentication to the broker, and the client sent a request other than `ApiVersions` or a SASL request before it authenticated. | Configure the client to authenticate with SASL. |
| The client's connection closes, and the Gateway logs `Client authentication failed: The SASL handshake did not complete within <n> ms`. | The endpoint delegates authentication to the broker, and the handshake took longer than `kafka.delegateHandshakeTimeout`. The Gateway closes the connection to the client and the connection to the broker. | Check the broker's response time, or raise the setting. See [Set the delegate handshake timeout](configure-the-kafka-client-and-gateway.md#set-the-delegate-handshake-timeout). |
| The client receives `SASL_AUTHENTICATION_FAILED` with the message `Invalid <mechanism> message`. | The endpoint delegates authentication to the broker, and the Gateway couldn't read the client's SASL message. For example, a `PLAIN` message is missing one of its three parts. | Check the client's SASL mechanism and credentials. |
| The client receives `SASL_AUTHENTICATION_FAILED` with the message `Cannot change principals during re-authentication`, and the connection closes. | The endpoint delegates authentication to the broker, and the client re-authenticated as another principal than the one it first authenticated with. | Re-authenticate with the same credentials, or open a new connection to authenticate as another principal. |
| The endpoint delegates authentication to the broker, and the client receives an authentication error from the broker. | The broker rejected the client's credentials. The Gateway passes the broker's answer to the client. For a refused `OAUTHBEARER` token, the error is `SASL_AUTHENTICATION_FAILED` with the broker's status, for example `invalid_token`. | Check the client's credentials on the broker. For `OAUTHBEARER`, check the token's issuer, audience, and expiration. |
| The Gateway logs `Upstream broker SASL authentication failed: <cause>`. | The endpoint delegates authentication to the broker, and authentication with the client's SASL credentials failed. | Check the client's SASL credentials and mechanism. |
| The Gateway logs `Upstream broker authentication failed: <cause>`. | The broker rejected the credentials in the endpoint's security configuration. | Check the security configuration of the API's endpoint. See [Security protocols](create-and-configure-kafka-apis/configure-kafka-apis/endpoints.md#security-protocols). |

For mTLS plans, see [Certificate validation errors](plans.md#certificate-validation-errors).

## Producing or consuming fails or times out

These failures happen after the client's first connection to the bootstrap server works.

| What you see | Cause | What to do |
| --- | --- | --- |
| The client reaches the bootstrap server, but it can't produce or consume. | After the first connection, the client connects to each broker through a host name that the Gateway advertises. By default, this host name combines a prefix, the broker ID, the API's host, and the Gateway's domain. The client can't resolve or reach one of these host names. | Make sure that every broker host name resolves to the Gateway. See [Broker mapping](configure-the-kafka-client-and-gateway.md#broker-mapping). For a Virtual Cluster, see [Virtual Cluster Broker Addressing](virtual-cluster-broker-addressing.md#troubleshooting). |
| A request times out on the client, and the Gateway logs `Unable to correlate the received response with its corresponding request. Ignoring`. | The broker answered after the Gateway's request timeout, which is 35 seconds by default. The Gateway drops the late answer. | Check the broker's response time. For the Gateway's request timeout, see [Deploy the Kafka Gateway for High Availability](deploy-the-kafka-gateway-for-high-availability.md). |

For the idle timeout of a load balancer in front of the Gateway, see [Deploy the Kafka Gateway for High Availability](deploy-the-kafka-gateway-for-high-availability.md).

## Access is refused

When the Kafka ACL policy or the broker refuses a request, the client gets an error code for that request, and the connection stays open. A producer that doesn't wait for acknowledgments is the exception.

| What you see | Cause | What to do |
| --- | --- | --- |
| The client receives `TOPIC_AUTHORIZATION_FAILED`, `GROUP_AUTHORIZATION_FAILED`, or `TRANSACTIONAL_ID_AUTHORIZATION_FAILED`, and the API has a Kafka ACL policy. | No ACL in the policy grants the operation on that topic, group, or transactional ID. | Add an ACL that grants the operation on the resource. See [Kafka ACL](../create-and-configure-apis/apply-policies/policy-reference/kafka-acl.md). |
| The client receives `CLUSTER_AUTHORIZATION_FAILED`, and the API has a Kafka ACL policy. | The policy has no ACL, no ACL grants the operation that the request needs, or the policy doesn't support the type of request, which it refuses whatever its ACLs. | Add the ACLs that the client needs. |
| A topic is missing from the list of topics that the client receives. | The Kafka ACL policy leaves out the topics that the client isn't allowed to describe. | Add an ACL that grants the **Describe** operation on the topic. |
| The connection of a producer that doesn't wait for acknowledgments closes, and its messages don't reach the topic. | The Kafka ACL policy refused the produce request. A producer set to `acks=0` expects no answer, so the Gateway closes the connection instead, as a Kafka broker does. | Add an ACL that grants the **Write** operation on the topic. |
| The client receives an authorization error, and the Kafka ACL policy grants the operation, or the API has no Kafka ACL policy. | The broker refused the request. The broker authorizes the identity that the Gateway connects with: the credentials in the endpoint's security configuration, or the client's own credentials when the endpoint delegates authentication to the broker. | Check the ACLs on the broker for that identity. |

For the other policies that can interrupt a request, see [Policy failures](create-and-configure-kafka-apis/configure-kafka-apis/policies.md#policy-failures).
