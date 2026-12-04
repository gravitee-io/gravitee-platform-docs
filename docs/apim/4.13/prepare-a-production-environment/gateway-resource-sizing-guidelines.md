---
description: Sizing guidance for the API Management 4.13 Gateway is under review. Learn what affects Gateway resource use and how to plan for availability.
metaLinks:
  alternates:
    - gateway-resource-sizing-guidelines.md
---

# Gateway Resource Sizing

{% hint style="warning" %}
**This guidance is under review.**

We've removed the Gateway sizing recommendations that were previously on this page while we update them. Resource needs depend on your traffic, policies, and deployment, so don't rely on earlier figures.

For accurate sizing for your setup, contact your Gravitee account team or Gravitee Support.
{% endhint %}

## Configure the JVM heap

You can set the JVM heap size for the Gateway with two environment variables:

* `GIO_MIN_MEM` sets the initial heap size (`Xms`).
* `GIO_MAX_MEM` sets the maximum heap size (`Xmx`).

If you don't set them, both default to `256m`. Set both variables to the same value to avoid heap resizing during normal operation.

{% tabs %}
{% tab title="Docker Compose" %}
1. In your `docker-compose.yml` file, go to the `gateway` service.
2. In the `environment` section, add `GIO_MIN_MEM` and `GIO_MAX_MEM` with the same value.

{% code title="docker-compose.yml" %}
```yaml
services:
  gateway:
    ...
    environment:
      - GIO_MIN_MEM=<heap-size>
      - GIO_MAX_MEM=<heap-size>
      ...
```
{% endcode %}

3. Run `docker compose up -d` to restart your containers with the new configuration.

At startup, the Gateway adds both variables to `JAVA_OPTS`.
{% endtab %}

{% tab title="Kubernetes (Helm)" %}
1. In your `values.yaml` file, go to the `gateway` section.
2. In the `env` list, add `GIO_MIN_MEM` and `GIO_MAX_MEM` with the same value.

{% code title="values.yaml" %}
```yaml
gateway:
  ...
  env:
    - name: GIO_MIN_MEM
      value: <heap-size>
    - name: GIO_MAX_MEM
      value: <heap-size>
```
{% endcode %}

3. Redeploy with `helm upgrade` and your values file.

At startup, the Gateway adds both variables to `JAVA_OPTS`.
{% endtab %}
{% endtabs %}

## What affects Gateway resource use

### The number of deployed APIs

Deployed APIs are maintained in memory. Increasing the number of deployed APIs consumes more memory.

### The number of plugins on an API

The more plugins you add to your APIs, the more demand you place on your Gateway, which could negatively impact latency. Some plugins, when badly configured or handling large payloads, can require excessive memory or CPU.

### Payload size

Some plugins, such as `json-xml`, `xslt`, and `cache`, load the entire payload into memory. When you use these plugins, account for your payload sizes when you allocate memory to the Gateway.

### Analytics and logging

Gravitee offers multiple methods to export analytics using [reporters](../analyze-and-monitor-apis/reporters/README.md). Depending on throughput and the level of precision used for logging, you may need to increase the memory or disk space of your Gateway and choose the reporter best suited to handle your traffic analytics.

### Cryptographic operations

TLS, JWT encryption and decryption, and signature verifications can be CPU intensive.

### High availability

To increase resilience and uptime, you must eliminate single points of failure (SPOF), ensure reliable crossover, and detect failures as they occur.

{% tabs %}
{% tab title="Eliminate SPOF" %}
One critical aspect of ensuring system reliability is the elimination of single points of failure (SPOFs). A single point of failure refers to any component within a system that, if it fails, will cause the entire system to fail. To mitigate this risk, redundancy is introduced, allowing for continued operation even if one component fails.

In the context of APIM, redundancy is achieved by deploying multiple instances of the APIM Gateway and optionally, Alert Engine. These instances are configured to operate in either Active/Active or Active/Passive mode, depending on the specific requirements and configurations of the system.

**Active/Active Mode**

In Active/Active mode, both instances of the component are actively processing requests or performing their respective functions simultaneously. This setup distributes the workload across multiple instances, thereby reducing the risk of overload on any single component. In the event of a failure in one instance, the remaining instance(s) continue to operate without interruption, ensuring continuous service availability.

**Active/Passive Mode**

Alternatively, Active/Passive mode involves designating one instance as active while the other remains in standby mode, ready to take over operations if the active instance fails. In this setup, the passive instance remains idle until it is needed, thereby conserving resources. Automatic failover mechanisms are employed to detect failures in the active instance and seamlessly transition operations to the passive instance without causing service disruptions.

<figure><img src="../.gitbook/assets/deployments and capacity.png" alt="A diagram contrasting an active/active load balancing setup, where the load balancer sends traffic to both gateways, with an active/passive failover setup, where the second path is dashed." width="563"><figcaption><p>Load balancer</p></figcaption></figure>

{% hint style="info" %}
**VM installation**

Use dedicated VMs for the Gateway and Alert Engine instances.
{% endhint %}
{% endtab %}

{% tab title="Reliable crossover" %}
To ensure seamless and reliable traffic distribution to the Gravitee API Gateways, it is essential to implement a robust load-balancing solution (e.g., Nginx, HAProxy, F5, Traefik, Squid, Kemp, LinuxHA, etc.). By placing a reliable load balancer in front of the Gateways, incoming requests can be efficiently distributed across multiple Gateway instances, thereby optimizing performance and enhancing system reliability.

**Health Checks**

Incorporating active or passive health checks into the load balancer configuration is essential for maintaining the reliability of the crossover setup. Health checks monitor the status and availability of backend Gateway instances, enabling the load balancer to make informed routing decisions and dynamically adjust traffic distribution based on the health and performance of each instance.

* **Active Health Checks**: Active health checks involve sending periodic probes or requests to the backend instances to assess their health and responsiveness. If an instance fails to respond within a specified timeout period or returns an error status, it is marked as unhealthy, and traffic is diverted away from it until it recovers.
* **Passive Health Checks**: Passive health checks rely on monitoring the actual traffic and responses from the backend instances. The load balancer analyzes the responses received from each instance and detects anomalies or errors indicative of a failure. Passive health checks are typically less intrusive than active checks but may have slightly longer detection times.

There are some key differences to note between active and passive health checks as noted in the table below:

|                         | Active health checks                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Passive health checks (circuit breakers)                                               |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Re-enable a backend** | Automatically re-enables a backend in the backend group as soon as it is healthy                                                                                                                                                                                                                                                                                                                                                                                                                            | Cannot automatically re-enable a backend in the backend group as soon as it is healthy |
| **Additional traffic**  | Produces additional traffic to the target                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Does not produce additional traffic to the target                                      |
| **Probe endpoint**      | Requires a known URL with a reliable status response in the backend to be configured as a request endpoint (e.g., "/"). By providing a custom probe endpoint for an active health checker, a backend can determine its health metrics and produce a status code to be consumed by Gravitee. Even though a target continues to serve traffic which looks healthy to the passive health checker, it can respond to the active probe with a failure status, essentially requesting to stop taking new traffic. | Does not require configuration                                                         |
{% endtab %}

{% tab title="Detect failures" %}
Monitoring the health and performance of Gravitee APIM Gateways and Management API is crucial for ensuring optimal operation and identifying potential issues before they impact users. By actively monitoring various metrics and endpoints, administrators can proactively address any anomalies and maintain the reliability of the API infrastructure.

**Gateway Internal API Endpoints**

The[ Gateway internal API](../configure-and-manage-the-platform/gravitee-gateway/gateway-internal-api.md) and [Management API Internal API](../configure-and-manage-the-platform/management-api/mapi-internal-api.md) provide a set of RESTful endpoints that enable administrators to retrieve vital information about the node status, configuration, health, and monitoring data.

**Mock Policy for Active Health Checks**

Utilizing an API with a [Mock policy](../create-and-configure-apis/apply-policies/policy-reference/mock.md) enables administrators to perform active health checks on the Gravitee APIM Gateways. By configuring mock endpoints that simulate various scenarios, such as successful requests, timeouts, or errors, administrators can verify the Gateway's responsiveness and behavior under different conditions.

**Prometheus Metrics**

[Integration with Prometheus](../kafka-gateway/expose-metrics-to-prometheus.md) allows administrators to expose and collect metrics related to Gravitee APIM Gateways. By accessing the `/_node/metrics/prometheus` endpoint on the internal API, administrators can retrieve detailed metrics with customizable labels, enabling them to monitor system performance and identify trends over time.
{% endtab %}
{% endtabs %}
