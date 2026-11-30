---
description: The Kafka Gateway is a protocol-aware proxy rewriting broker addresses in API Management 4.13. Learn how to deploy it for high availability.
---

# Deploy the Kafka Gateway for High Availability

## Overview

The Gravitee Kafka Gateway is a protocol-aware proxy. It reads native Kafka frames, and rewrites the broker addresses in `Metadata`, `FindCoordinator`, and `DescribeCluster` responses so that clients always reconnect through the gateway instead of dialing the brokers directly.

<figure><img src="../.gitbook/assets/kafka-gateway-ha-protocol-aware-proxy.png" alt="A diagram of a Kafka client sending the Kafka protocol to the Gravitee Kafka Gateway, which reads the protocol and rewrites broker addresses before passing it to the real brokers."><figcaption><p>The Kafka gateway reads the Kafka protocol and rewrites broker addresses so clients reconnect through the gateway instead of dialing the brokers directly.</p></figcaption></figure>

This page explains why the gateway scales horizontally, how to put a load balancer in front of it, and what else in the path needs to be redundant for the deployment to count as highly available. It builds on the listener and routing configuration described in [Configure the Kafka Client & Gateway](configure-the-kafka-client-and-gateway.md).

## Why the Kafka gateway scales horizontally

A Kafka client doesn't work like an HTTP client. It first connects to a bootstrap address, receives a map of the whole cluster, and then opens a separate, long-lived connection to each broker it needs, such as the leader for a partition or the coordinator for its consumer group. Every broker needs its own stable address.

In a standard single-cluster deployment, a gateway instance holds no state that another instance needs. Everything tied to a connection stays inside the one instance that owns it:

* The SASL handshake and the authenticated principal.
* Request ordering and correlation for that socket.
* The broker address mapping, which each instance rebuilds on its own from the first `Metadata` response it sees.

Because nothing is shared and nothing coordinates between instances, you run as many gateway replicas as you like behind a plain TCP load balancer, and you don't need session affinity for correctness.

From APIM 4.13.2, an endpoint group, a Kafka cluster, or a Virtual Cluster can set a **Backend metadata max age (seconds)**. Each instance then refreshes its broker address mapping and its list of topics about once per max age, not on every new client connection. The instances still don't coordinate. An instance that hasn't seen a topic looks it up on the brokers the first time a client fetches from it. Instances that share a distributed cache also share the topics they learn. The distributed cache can be Hazelcast or, from APIM 4.13.4, Redis. See [Cache](../prepare-a-production-environment/cache.md) and [Bound the gateway's own metadata requests](create-and-configure-kafka-apis/configure-kafka-apis/endpoints.md#bound-the-gateways-own-metadata-requests).

<figure><img src="../.gitbook/assets/kafka-gateway-ha-session-sequence.png" alt="A sequence diagram of a Kafka session, showing the bootstrap phase where the client connects through a load balancer with SNI preserved, the gateway performs a SASL handshake, requests metadata, rewrites the broker addresses, and returns a rewritten broker map, then a per-broker phase where each broker opens its own TCP connection and the gateway proxies produce and fetch calls."><figcaption><p>A single client session through the gateway. The gateway rewrites broker addresses during bootstrap, and any instance in the pool serves each per-broker connection.</p></figcaption></figure>

## How clients reach a broker: SNI routing

By default, the gateway uses host-based (SNI) routing, set with `kafka.routingMode` (default `host`). It runs one TLS listener, set with `kafka.port` (default `9092`) and shared by every Kafka API. The gateway reads the SNI hostname from the TLS handshake to work out which API and broker the client wants.

Because routing depends on the SNI hostname, TLS is required, and every advertised broker hostname has to resolve to the gateway. In practice, that means wildcard DNS pointing at the load balancer. For the hostname scheme and the bootstrap domain, see [Configure the Kafka Client & Gateway](configure-the-kafka-client-and-gateway.md).

The alternative is port-based routing (`kafka.routingMode=port`), which assigns each plan a dedicated port and uses plain TCP. For that setup, see [Configure Kafka Port Routing](configuring-kafka-port-routing-gateway-and-console.md).

## Put an L4 load balancer in front

Most setups go wrong at the load balancer, so be precise about two things:

* **Use a TCP (Layer 4) load balancer.** An HTTP/Layer 7 proxy mangles the Kafka binary protocol. Don't put one in the path.
* **Pass TLS through. Don't terminate it.** In SNI routing, TLS has to end at the gateway so the SNI hostname survives the trip. If you terminate TLS at the load balancer, the gateway has nothing to route on and routing breaks silently.

Two more settings are worth checking:

* **Skip session affinity.** It isn't needed, and relying on it hides problems. Plain round-robin is fine.
* **Set a generous idle timeout.** Kafka connections stay open a long time. Set the load balancer idle timeout well above the client's `connections.max.idle.ms`. Ten minutes or more is a sensible floor.

<figure><img src="../.gitbook/assets/kafka-gateway-ha-clients-to-gateways.png" alt="A diagram of Kafka producers and consumers resolving a wildcard DNS record to a single load balancer address, which passes TLS through with SNI preserved to a stateless gateway deployment of three replicas."><figcaption><p>Clients resolve wildcard DNS to one L4 load-balancer address that passes TLS through to the stateless gateway pool.</p></figcaption></figure>

## What happens when a gateway fails

A connection is a TCP socket owned by one gateway instance. If that instance goes away, only the clients on it lose their sockets. Every other client carries on untouched. The affected clients reconnect through the load balancer, land on a healthy instance, re-bootstrap, and resume. Standard Kafka clients recover on their own, usually within a sub-second blip and with no manual action.

Run three or more replicas so that losing one instance still leaves headroom for a rolling update.

<figure><img src="../.gitbook/assets/kafka-gateway-ha-gateway-failover.png" alt="A diagram of gateway failover, where one gateway dies, its clients see the connection drop, reconnect through the load balancer, land on a healthy gateway and re-bootstrap, leaving a short blip with no data loss and no manual action, while the other gateways are untouched."><figcaption><p>When a gateway instance fails, only its clients reconnect through the load balancer and resume on a healthy instance. Every other client is untouched.</p></figcaption></figure>

## Gateway deployment recommendations

Apply the following when you deploy the gateway pool:

| Aspect | Recommendation |
| --- | --- |
| Replicas | At least 3, so the pool survives one loss plus a rolling update. |
| Spread | Anti-affinity across nodes and availability zones. |
| Event-loop instances | Leave `kafka.instances` at its default of `0`, which uses the Vert.x default event-loop pool size. Vert.x sizes this at twice the number of available CPU cores. |
| Disruption budget | A `PodDisruptionBudget` of `minAvailable: 2`, so a drain never reduces the pool to one. |
| Request timeout | `kafka.requestTimeout` defaults to `35s`. Raise it only if the brokers are genuinely slow. |
| Rollouts | `maxUnavailable: 0` and `maxSurge: 1` for clean rolling updates. |

Kafka proxying is bound by connections and throughput, not CPU. Give the gateway network headroom, and watch the file-descriptor limits, because every client connection and every broker connection is an open socket. For baseline resource allocations, see [Gateway Resource Sizing](../prepare-a-production-environment/gateway-resource-sizing-guidelines.md).

### Size direct memory for consumers

The gateway holds each Fetch response in direct memory, outside the JVM heap, until the client socket accepts it. A consumer that reads slowly or stops reading keeps about one response per connection in memory until it reads or disconnects. Pipelined Fetch requests on a connection do not add to this, but the gateway has no limit on the total across connections.

Estimate the direct memory that consumers can hold:

```text
direct memory  =  connections fetching  x  largest Fetch response  x  1.4

largest Fetch response  =  the lower of
                           fetch.max.bytes
                           partitions fetched from one broker x max.partition.fetch.bytes
```

For example, 80 connections that each fetch 12 partitions at the default `max.partition.fetch.bytes` of 1 MiB can hold 80 x 12 MiB x 1.4, which is about 1.3 GiB.

A connection limit bounds this total. See [Limit client connections](configure-the-kafka-client-and-gateway.md#limit-client-connections).

Use this estimate to set `-XX:MaxDirectMemorySize`, not the connection limit. In load tests with a 1 GiB heap, 50 consumers reading 4 MB fetches with no pause filled the heap. The preceding estimate gives about 280 MB of direct memory for the same consumers. Size the connection limit from the heap, as described in [Choose the per-GiB value](configure-the-kafka-client-and-gateway.md#choose-the-per-gib-value).

Set the limit explicitly. By default, the JVM allows as much direct memory as the maximum heap, so a pod with a 5 GiB limit and a 3 GiB heap can try to use more direct memory than it has, and the pod is killed. Pass `-XX:MaxDirectMemorySize` in `JAVA_OPTS` so that the heap, direct memory, and the other memory the JVM uses all fit in the pod limit:

```yaml
env:
  - name: JAVA_OPTS
    value: -XX:MaxDirectMemorySize=1536m
```

When the gateway reaches this limit, it logs out-of-memory errors and keeps running, and some consumers can stop receiving records until their connection closes. A group of consumers starting at the same time can reach the limit briefly. If this happens under normal traffic, add replicas, raise the limit along with the pod memory, or lower `max.partition.fetch.bytes` and `fetch.max.bytes` on the consumers.

## Stop routing to a full gateway

Every gateway instance can bound its client connections with `kafka.maxConnections` or `kafka.maxConnectionsPerGiB`, and refuses new clients above the limit. To stop new connections reaching an instance before it is full, turn on the readiness check and let the orchestrator remove the instance from routing. For the keys and the thresholds, see [Report readiness near the connection limit](configure-the-kafka-client-and-gateway.md#report-readiness-near-the-connection-limit).

Name the `kafka-readiness` probe in the readiness probe path only. The gateway's health endpoint does not evaluate it unless the `probes` parameter lists it:

```yaml
readinessProbe:
  httpGet:
    path: /_node/health?probes=http-server,kafka-server,kafka-readiness
    port: 18082
  periodSeconds: 5
  failureThreshold: 2
livenessProbe:
  httpGet:
    path: /_node/health?probes=http-server,kafka-server
    port: 18082
```

Port `18082` is the default port of the gateway technical API. Use the port your deployment configures.

Keep `kafka-readiness` out of the liveness probe. A full instance is alive: it only needs to stop receiving new connections, and a failing liveness probe restarts it and drops every open connection.

Readiness is per instance. When one pod reports not ready, the Kubernetes service stops routing new connections to that pod and keeps routing to the others. Existing connections on that pod stay open. Because the load balancer in front of the gateway pool can take a few seconds to react, leave headroom between the threshold and the limit.

### Size the headroom

Pick `kafka.readiness.notReadyPercent` so that the connections still available when the instance turns not ready cover the connections that arrive before routing stops:

```text
limit x (100 - notReadyPercent) / 100  >=  new connections per second per pod
                                           x (periodSeconds x failureThreshold + load balancer propagation seconds)
```

For example, with a limit of 2000 connections, `notReadyPercent: 90` leaves 200 connections of headroom. Take 10 new connections per second per pod, a probe of `periodSeconds: 5` and `failureThreshold: 2`, and 10 seconds of load balancer propagation. The instance needs 10 x (5 x 2 + 10) = 200 connections of headroom, which is just enough.

Keep `readyPercent` well below `notReadyPercent`, so an instance that is back under the limit does not flap in and out of the pool.

### Scale before the limit

Readiness removes an instance from routing but does not add capacity. To add instances before the pool runs out of room, scale on the `kafka_gateway_connection_usage` gauge, which is a ratio from `0` to `1`. The following HorizontalPodAutoscaler assumes the Prometheus adapter exposes the gauge as a pod metric:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: kafka-gateway
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: kafka-gateway
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Pods
      pods:
        metric:
          name: kafka_gateway_connection_usage
        target:
          type: AverageValue
          averageValue: "700m"
```

`700m` is a usage of `0.7`. Set the target below `kafka.readiness.readyPercent / 100`, so the pool scales out before any instance turns not ready.

## Make the whole path redundant

A perfectly redundant gateway still goes down if the rest of the path isn't redundant.

* **Backend Kafka cluster.** Follow Kafka's own high-availability guidance: a replication factor of 3 or more, `min.insync.replicas=2`, and brokers spread across availability zones. See the [Apache Kafka documentation](https://kafka.apache.org/documentation/). Leadership changes need no reconfiguration. When a leader moves, the client re-fetches metadata and the gateway rewrites the new leader's address, so rolling broker restarts are safe as long as the cluster keeps quorum.
* **Control plane.** Gateways keep serving live traffic even if the control plane has a wobble, because each one works from its own local copy of the config. For a genuinely highly available setup, run the control plane redundantly too: two or more Management API instances, a three-node MongoDB replica set for API definitions and plans, and a three-node Elasticsearch or OpenSearch cluster for analytics and logs. If the config poll fails for a while, you lose only the ability to push new config. Traffic that's already flowing keeps flowing.

<figure><img src="../.gitbook/assets/kafka-gateway-ha-control-plane-and-brokers.png" alt="A diagram of three stateless gateway replicas polling a separate highly available control plane of two management API instances backed by a MongoDB replica set and Elasticsearch, while proxying Kafka traffic to three backend brokers replicated across availability zones."><figcaption><p>Each tier is independently redundant: a stateless gateway pool, a multi-AZ Kafka cluster, and a separately highly available control plane.</p></figcaption></figure>

## Virtual cluster (MESH) mode caveat

Everything above holds for the standard single-cluster deployment, where gateways share nothing. Virtual cluster (MESH) mode is different: it keeps shared state in a distributed cache. A multi-pod gateway deployment that uses MESH requires a distributed cache plugin for correctness, for example to keep idempotent producers consistent across pods. The plugin can be Hazelcast or, from APIM 4.13.4, Redis. Without it, each pod falls back to a local in-memory cache and loses cross-pod consistency: an idempotent or transactional producer whose connections land on different pods gets `PRODUCER_FENCED`.

{% hint style="warning" %}
On APIM 4.13.3 and earlier, native Kafka APIs don't deploy when `cache.type` is `redis`. Use the Hazelcast cache plugin for multi-pod MESH on those versions.
{% endhint %}

If MESH is in use, the affinity-free property doesn't automatically hold. Confirm the distributed cache is configured before you rely on the same horizontal-scaling behavior.

## Deployment checklist

Confirm each of the following before you call the deployment highly available:

* An L4 load balancer with TLS passthrough, the SNI hostname preserved, and a long idle timeout.
* Wildcard DNS that resolves every advertised broker hostname to the load balancer, with a matching wildcard or SAN certificate.
* Three or more stateless gateway replicas, anti-affinity, and a `PodDisruptionBudget` of `minAvailable: 2`.
* A `-XX:MaxDirectMemorySize` value that fits in the pod limit, sized for your consumers.
* A connection limit and the `kafka-readiness` probe on the readiness path, with headroom sized for your connection rate.
* A backend Kafka cluster with a replication factor of 3 or more, `min.insync.replicas=2`, and brokers spread across availability zones.
* A redundant control plane: two or more Management API instances, a three-node MongoDB replica set, and a three-node Elasticsearch or OpenSearch cluster.
* Confirmation of whether virtual cluster (MESH) mode is in use, and a distributed cache plugin if it is.
