---
description: The technology stacks and deployment methods for a Classic Cloud hybrid API Management 4.14 install. Compare the options available.
metaLinks:
  alternates:
    - ./
---

# Classic Cloud hybrid installation

## Deployment methods

Gravitee APIM can be installed using the following technology stacks and deployment methods.

### Docker

* [docker-compose.md](docker/docker-compose.md "mention")
* Docker CLI

### Kubernetes

* Vanilla Kubernetes
* AWS EKS
* Azure AKS
* [gcp-gke.md](kubernetes/gcp-gke.md "mention")
* OpenShift

### Linux

* RPM
* .ZIP

### Windows

* .ZIP

## Gateway and Bridge compatibility versions

The Bridge and APIM Gateway versions used for your hybrid deployment must be compatible per the tables below.

The following table lists the Gateway versions supported by each Bridge version.

| Bridge version | Supported Gateway versions |
| -------------- | -------------------------- |
| 4.5.x          | 4.2.x to 4.5.x             |
| 4.6.x          | 4.3.x to 4.6.x             |
| 4.7.x          | 4.4.x to 4.7.x             |
| 4.8.x          | 4.5.x to 4.8.x             |
| 4.9.x          | 4.6.x to 4.9.x             |
| 4.10.x         | 4.7.x to 4.10.x            |
| 4.11.x         | 4.8.x to 4.11.x            |
| 4.12.x         | 4.9.x to 4.12.x            |
| 4.13.x         | 4.10.x to 4.13.x           |
| 4.14.x         | 4.11.x to 4.14.x           |

The following table lists the Bridge versions supported by each Gateway version.

| Gateway version | Supported Bridge versions |
| --------------- | ------------------------- |
| 4.5.x           | 4.5.x to 4.8.x            |
| 4.6.x           | 4.6.x to 4.9.x            |
| 4.7.x           | 4.7.x to 4.10.x           |
| 4.8.x           | 4.8.x to 4.11.x           |
| 4.9.x           | 4.9.x to 4.12.x           |
| 4.10.x          | 4.10.x to 4.13.x          |
| 4.11.x          | 4.11.x to 4.14.x          |
| 4.12.x          | 4.12.x to 4.14.x          |
| 4.13.x          | 4.13.x to 4.14.x          |
| 4.14.x          | 4.14.x                    |

## Architecture

<figure><img src="../../.gitbook/assets/hybrid-installation-and-configuration-gu-24-1-1.png" alt="A diagram splitting the platform into a control plane managed by Gravitee, holding the console, portal, management API, databases, and SaaS gateways, and a data plane managed by the customer, holding the API gateway and its rate limit and cache storage."><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/hybrid-installation-and-configuration-gu-26-1.png" alt="A diagram of a hybrid deployment, with a customer-hosted data plane of load-balanced gateways, backend services, Redis, and Logstash on the left, connected over HTTPS to a Gravitee-managed control plane of CloudGate, an S3 bucket, the management API, databases, consoles, and access management on the right."><figcaption></figcaption></figure>
