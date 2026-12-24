---
description: Federate event APIs from the Solace Event Portal into API Management 4.14. Learn how the integration works with an event mesh.
metaLinks:
  alternates:
    - solace.md
---

# Federate APIs from Solace

## Overview

Solace is an advanced event broker that enables an event mesh architecture. Solace Event Portal acts as an API portal for events, and Gravitee's Solace federation agent integrates with this platform to manage Event APIs.

## Prerequisites

Before you install the Solace federation agent, complete the following steps:

* Obtain access to a Solace PubSub+ Cloud account. For more information, see [creating a Solace event portal to manage Event API.](https://api.solace.dev/cloud/reference/apim-getting-started)
* Install Gravitee API Management version 4.4 or later, with an enterprise license. For more information about Enterprise edition, see[ Enterprise Edition Licensing.](../../../introduction/enterprise-edition-licensing.md#license-support)
* Create an access token. For more information, see [how to create a service account and an access token.](../federation-agent-service-account.md)
* Generate Solace API token with appropriate permissions. See [#minimum-solace-permissions-required-by-the-agent](solace.md#minimum-solace-permissions-required-by-the-agent "mention")
* To let consumers choose topic filters in the subscription form, and to let a plan follow the new versions of an Event API Product, use Solace federation agent 2.5.0 or later. Agent 2.8.1 or later is recommended: before it creates anything in Solace, it refuses a subscription that Solace would refuse. For more information, see [#let-consumers-choose-topic-filters](solace.md#let-consumers-choose-topic-filters "mention") and [#event-api-product-versions-and-subscriptions](solace.md#event-api-product-versions-and-subscriptions "mention").

## Integrate Solace with Gravitee APIM

To integrate Solace with Gravitee APIM, complete the following steps:

1. [#create-a-solace-integration-in-the-grvaitee-apim-console](solace.md#create-a-solace-integration-in-the-grvaitee-apim-console "mention")
2. [#run-the-solace-federation-agent](solace.md#run-the-solace-federation-agent "mention")

### Create a Solace integration in the Grvaitee APIM Console

1.  From the Dashboard, click **Integrations.**

    <figure><img src="../../../.gitbook/assets/govern-apis-federation-3rd-party-provide-16-1-1.png" alt="The API Management console dashboard with Integrations highlighted in the left navigation menu."><figcaption></figcaption></figure>
2.  Click **Create Integration**.

    <figure><img src="../../../.gitbook/assets/govern-apis-federation-3rd-party-provide-18-2.png" alt="The Integrations page in the API Management console, with the Create Integration button highlighted above a table of existing integrations."><figcaption></figcaption></figure>
3.  Select **Solace**, and then click **Next**.

    <figure><img src="../../../.gitbook/assets/select-solace-and-click-next.png" alt="The Choose Provider step of the Create Integration wizard, with Solace selected among the available providers."><figcaption></figcaption></figure>
4.  Type the **Integration Name.**

    <figure><img src="../../../.gitbook/assets/solace-integration-name-and-description.png" alt="The Enter Information step of the Create Integration wizard, with a Solace integration name and description filled in."><figcaption></figcaption></figure>
5.  (Optional) Type the **Description** for the integration.

    <figure><img src="../../../.gitbook/assets/govern-apis-federation-3rd-party-provide-61-1.png" alt="The Enter Information step of the Create Integration wizard for a Solace integration, with the Create Integration button highlighted."><figcaption></figcaption></figure>
6.  Click **Create Integration**.

    <figure><img src="../../../.gitbook/assets/click-create-integration-solace.png" alt="The Enter Information step of the Create Integration wizard for a Solace integration, with the Create Integration button highlighted."><figcaption></figcaption></figure>
7.  From the Integration overview tab, copy the **Integration ID**. You need this ID for the agent configuration.

    <figure><img src="../../../.gitbook/assets/copy-solace-integraiton-id.png" alt="The Overview page of a Solace integration, showing the provider, a disconnected agent, and a partly masked integration identifier."><figcaption></figcaption></figure>

### Run the Solace federation agent

You can deploy the Solace federation agent using either of the following installation methods:

* [#docker-compose](solace.md#docker-compose "mention")
* [#helm](solace.md#helm "mention")

### Docker Compose

1.  Copy the following configuration, and then save it to your Docker Compose file:

    ```yaml
    services:
      integration-agent:
        image: graviteeio/federation-agent-solace:${AGENT_VERSION:-latest}
        restart: always
        environment:
          # Classic or self-hosted APIM: Configure WS endpoints
          - gravitee_integration_connector_ws_endpoints_0=${WS_ENDPOINTS}
          - gravitee_integration_connector_ws_headers_0_name=Authorization
          - gravitee_integration_connector_ws_headers_0_value=bearer ${WS_AUTH_TOKEN}
          # NextGen Cloud APIM: Replace the three WS endpoint lines above with the following line
          # - gravitee_cloud_token=${GRAVITEE_CLOUD_TOKEN}
          - gravitee_integration_providers_0_integrationId=${INTEGRATION_ID}
          - gravitee_integration_providers_0_type=solace
          - gravitee_integration_providers_0_configuration_authToken=${SOLACE_AUTH_TOKEN}
          - gravitee_integration_providers_0_configuration_url=${SOLACE_ENDPOINT:-https://apim-production-api.solace.cloud/api/v2/apim}
          - gravitee_integration_providers_0_configuration_0_appDomains=${SOLACE_APPLICATION_0_DOMAIN:-}
    ```
2.  Create a file named `.env` in the same directory as your Docker Compose file, and then add the following environment variables:

    ```dotenv
    ## GRAVITEE PARAMETERS ##

    # Classic or self-hosted APIM: Configure WS endpoints
    # Gravitee APIM management API URL, typically suffixed with the path /integration-controller
    WS_ENDPOINTS=https://[your-APIM-management-API-host]/integration-controller

    # Gravitee APIM token to be used by the agent
    WS_AUTH_TOKEN=[your-token]

    # ID of the APIM integration you created for this agent
    INTEGRATION_ID=[your-integration-id]

    # APIM organization ID, example: DEFAULT
    WS_ORG_ID=[organization-id]

    # NextGen Cloud APIM: Uncomment the following line and remove WS_ENDPOINTS, WS_AUTH_TOKEN, and WS_ORG_ID above
    # For more information, see https://documentation.gravitee.io/apim/hybrid-installation-and-configuration-guides/next-gen-cloud#cloud-token
    # GRAVITEE_CLOUD_TOKEN=[your-cloud-token-for-federation-agent]

    # Optionally specify a specific version of the agent, default will be latest
    # AGENT_VERSION=1.1.0

    ## SOLACE PARAMETERS ##

    # Solace endpoint (common for all Solace customers)
    SOLACE_ENDPOINT=https://apim-production-api.solace.cloud/api/v2/apim

    # Solace API token
    SOLACE_AUTH_TOKEN=[your-solace-token]

    # Optional: Filter for one or more Solace application domains
    SOLACE_APPLICATION_0_DOMAIN=[your-application-domain]
    ```
3. Replace the following placeholder values with your own configuration:
   * `[your-APIM-management-API-host]`: Your Gravitee APIM management API URL.
   * `[your-token]`: Your Gravitee APIM access token.
   * `[your-integration-id]`: The Integration ID from the Gravitee Console.
   * `[organization-id]`: (for example, DEFAULT) Your APIM organization ID.
   * `[your-solace-token]`: Your Solace API token.
   * (Optional) `[your-application-domain]`: Your Solace application domain for filtering.
4.  Pull the latest Docker image using the following command:

    ```shellscript
    docker compose pull
    ```
5.  Start the agent in the background with the following command:

    ```bash
    docker compose up -d
    ```

#### Verification

1.  In the Gravitee API Management console, after refreshing, you should now see the agent's status set to **Connected**.

    <figure><img src="../../../.gitbook/assets/copy-solace-integraiton-id (1).png" alt="The Overview page of a Solace integration after the agent connects, with Connected shown in both the menu and the agent connection field."><figcaption></figcaption></figure>
2. (Optional) If the Agent Connection shows as `Disconnected`, inspect the agent container logs for error messages.

### Helm

To deploy the federation agent to your Kubernetes cluster, complete the following steps:

#### Update your Helm Chart

* Add the Gravitee Helm repository and update it to ensure you have access to the latest charts:

```shellscript
helm repo add gravitee https://helm.gravitee.io

helm repo update
```

#### Configure the Federation Agent Helm values

Create the Helm values file based on your APIM management API's certificate setup. You can use the default configuration or custom certificate configuration.

#### Default configuration

1.  This configuration uses the default Java truststore for your APIM management API certificates. Create a file named `federation-agent-solace-values.yaml` in your working directory, and then copy the following configuration:<br>

    ```yaml
    # =========================
    # Kubernetes / RBAC
    # =========================
    kubernetes:
      serviceAccount:
        managed: true
        roleRules:
          - apiGroups:
              - ""
            resources:
              - configmaps
              - secrets
            verbs:
              - get
              - list
              - watch

      deployment:
        image:
          repository: graviteeio
          name: federation-agent-solace
          tag: 4.12.0

        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "250m"

    # =========================
    # Gravitee / Solace Agent
    # =========================
    config:
      graviteeYml:
        services:
          core:
            http:
              enabled: true
              port: 18084
              host: 0.0.0.0
              authentication:
                type: basic
                users:
                  admin: adminadmin
          metrics:
            enabled: false
            prometheus:
              enabled: false
        
        # Optional: Only if using Gravitee Cloud
        cloud:
          token: [your-cloud-token]
        
        integration:
          connector:
            ws:
              endpoints:
                - https://[your-APIM-management-API-host]/integration-controller
              headers:
                - name: Authorization
                  value: bearer [your-token]
          
          providers:
            - type: solace
              integrationId: [your-integration-id]
              configuration:
                authToken: [your-solace-token]
                url: https://apim-production-api.solace.cloud/api/v2/apim
                appDomains:
                  - [your-application-domain]
    ```
2. Make the following modifications to your `federation-agent-solace-values.yaml` file:
   * Replace `[your-cloud-token]` with your Gravitee Cloud token or remove the entire `cloud:` section if using self-hosted APIM.
   * Replace `[your-APIM-management-API-host]` with your APIM management API URL. For example, `apim.example.com` or `gravitee-apim-api.gravitee-apim.svc.cluster.local:8083` for internal Kubernetes service.
   * Replace `[your-token]` with your service account bearer token.
   * Replace `[your-integration-id]` with the Integration ID.
   * Replace `[your-solace-token]` with your Solace API token.
   * (For filtering only) Replace `[your-application-domain]` with your Solace application domain.
3.  Deploy the federation agent to your Kubernetes cluster by running the following command:

    ```shellscript
    helm install federation-agent-solace \
      gravitee/federation-agent \
      -f federation-agent-solace-values.yaml \
      -n gravitee-apim \
      --create-namespace
    ```

#### Custom certificate configuration

1.  This configuration includes custom truststore volume mounts for certificates from private certificate authorities or self-signed certificates. Create a file named `federation-agent-solace-values.yaml`, and then copy the following configuration:

    ```yaml
    # =========================
    # Kubernetes / RBAC
    # =========================
    kubernetes:
      serviceAccount:
        managed: true
        roleRules:
          - apiGroups:
              - ""
            resources:
              - configmaps
              - secrets
            verbs:
              - get
              - list
              - watch
      
      extraVolumes: |
        - name: custom-truststore
          secret:
            secretName: solace-truststore

      deployment:
        image:
          repository: graviteeio
          name: federation-agent-solace
          tag: 4.12.0
        
        extraVolumeMounts: |
          - name: custom-truststore
            mountPath: /opt/graviteeio-federation-agent/truststore
            readOnly: true

        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "250m"

    # =========================
    # Gravitee / Solace Agent
    # =========================
    config:
      graviteeYml:
        services:
          core:
            http:
              enabled: true
              port: 18084
              host: 0.0.0.0
              authentication:
                type: basic
                users:
                  admin: adminadmin
          metrics:
            enabled: false
            prometheus:
              enabled: false
        
        # Optional: Only if using Gravitee Cloud
        cloud:
          token: [your-cloud-token]
        
        integration:
          connector:
            ws:
              endpoints:
                - https://[your-APIM-management-API-host]/integration-controller
              headers:
                - name: Authorization
                  value: bearer [your-token]
              ssl:
                truststore:
                  # Type can be: JKS, PKCS12, or PEM
                  type: PKCS12
                  path: /opt/graviteeio-federation-agent/truststore/my_truststore.p12
                  password: secret://kubernetes/solace-truststore:password?namespace=gravitee-apim
          
          providers:
            - type: solace
              integrationId: [your-integration-id]
              configuration:
                authToken: [your-solace-token]
                url: https://apim-production-api.solace.cloud/api/v2/apim
                appDomains:
                  - [your-application-domain]
    ```

{% hint style="info" %}
If your APIM management API uses certificates that require a custom truststore, you must create the truststore and add it to Kubernetes as a secret before deploying the agent.
{% endhint %}

2. Make the following modifications to your `federation-agent-solace-values.yaml` file:
   * Replace `[your-cloud-token]` with your Gravitee Cloud token or remove the entire `cloud:` section if using self-hosted APIM.
   * Replace `[your-APIM-management-API-host]` with your APIM management API URL. For example, `apim.example.com` or `gravitee-apim-api.gravitee-apim.svc.cluster.local:8083` for internal Kubernetes service.
   * Replace `[your-token]` with your service account bearer token.
   * Replace `[your-integration-id]` with the Integration ID.
   * Replace `[your-solace-token]` with your Solace API token.
   * (optional, for filtering) Replace `[your-application-domain]` with your Solace application domain.
3.  Deploy the federation agent to your Kubernetes cluster by running the following command:

    ```shellscript
    helm install federation-agent-solace \
      gravitee/federation-agent \
      -f federation-agent-solace-values.yaml \
      -n gravitee-apim \
      --create-namespace
    ```

### Verification

1.  When the deployment is successful, verify the installation is running using the following command:<br>

    ```bash
    kubectl get pods -n gravitee-apim -l app.kubernetes.io/name=federation-agent
    ```

    The output should show the federation agent ready and running:

    ```bash
    NAME                                     READY   STATUS    RESTARTS   AGE
    federation-agent-solace-xxxxx-yyyyy      1/1     Running   0          30s
    ```
2.  Return to the Gravitee API Management console, refresh the page, and verify that the agent's status is set to **Connected**.<br>

    <figure><img src="../../../.gitbook/assets/govern-federation-solace-51.png" alt="The Overview page of a connected Solace integration, showing the provider, a connected agent, and a partly masked integration identifier."><figcaption></figcaption></figure>

## Minimum Solace permissions required by the agent

Below are the minimum permissions required by the agent to perform the required operations against the Solace management API. For more information on Solace permissions, see [the official Solace documentation](https://api.solace.dev/cloud/reference/apim-getting-started#api-authentication).

```bash
mission_control:access
services:get:self
service_requests:post:client_profile
services:get
ep_environment:get:*
modeled_event_broker:get:*
modeled_event_mesh:get:*
apim_event_api_product:*:*
apim_event_api_product:get:*
application_domain:get:*
event_designer:access
```

### Read access to the Solace Cloud organization

Starting with agent 2.6.0, the agent reads the Solace Cloud organization of its token when it connects to APIM, with `GET <cloudUrl>/api/v0/organization`. The `cloudUrl` setting of the provider defaults to `https://api.solace.cloud`, so the agent also needs outbound HTTPS access to that host. Give the Solace API token read access to the organization.

When the agent can't read the organization, APIM sends no command to the agent of the integration, so ingestions and subscriptions are held, and reports `Organization unreadable: give the agent's token read access to the Solace Cloud organization`. When the agent reads another organization than the one recorded for the integration, APIM holds the integration the same way and reports `Organization mismatch: reconnect the agent to <organization>`. When an agent older than 2.6.0 connects to an integration that an agent 2.6.0 or later already used, APIM reports `Agent downgraded: upgrade the agent`, and closing subscriptions of the integration is refused until the agent is upgraded.

## Let consumers choose topic filters

When an Event API Product has variables, for example `region` in the topic `orders/{region}/{storeId}`, a consumer can narrow a subscription to some values of these variables. The consumer picks or types the values in the subscription form of the API. Gravitee turns each value into a topic filter of the Solace access request, and Solace decides the access it grants. A subscription with topic filters never grants more than the plan.

### Requirements

* APIM 4.15 or later, and Solace federation agent 2.5.0 or later. An older agent doesn't tell APIM that it handles subscription form values, so APIM rejects every Solace subscription with a filled form field, with the reason `The federation agent of this API does not support subscription form values yet. Please contact the API administrator.` Subscriptions without values aren't affected.
* A subscription form assigned to the federated API. For more information about subscription forms, see [Creating and managing subscription forms](../../../secure-and-expose-apis/subscriptions/creating-and-managing-subscription-forms.md).
* An OAuth2 plan. Topic filters apply to OAuth2 subscriptions only. On a federated mTLS plan, the agent rejects a subscription when any field of the subscription form is filled, including fields that aren't variables.

### Variables published as API metadata

At each ingestion, the agent publishes every variable with a closed list of values (`enum`) as the API metadata `solace_param_<variable>`, with its values separated by commas. Use this metadata as the options of a form field.

* Free variables (`unbounded`) aren't published. Use a text field for them.
* A variable whose name is longer than 51 characters, or whose values add up to more than 1024 characters with the commas, isn't published. The agent logs a warning, and the form shows the fallback list.
* Values that Solace can't use as a topic filter are left out of the list. For the format, see [#values-a-consumer-can-enter](solace.md#values-a-consumer-can-enter "mention").
* The metadata isn't removed when a variable is deleted from the product or becomes free. It keeps the values of the last ingestion that published it.

### Create the subscription form

Write one field per variable that consumers can narrow:

* Set the `fieldKey` of the field to the name of the variable. Letter case is ignored, but when two variables of the product differ only by letter case, the field matches neither. A `fieldKey` can only contain letters, digits, `_`, and `-`, up to 100 characters. A field whose `fieldKey` isn't a variable of the product stays in the Gravitee subscription, where the approver or a policy can read it, and isn't sent to Solace as a filter. The agent logs it at the `DEBUG` level only, so check the spelling of each `fieldKey`.
* For an `enum` variable, use `gmd-select` with `options` set to the API metadata and a fallback list. The fallback list after `}:` is required, as for every EL expression in `options`. Add `multiple` to let the consumer choose several values, `searchable` for a long list, and `add-tag` to let the consumer type a value that isn't listed, such as `*`.
* For a free variable, use `gmd-input`. Only the Solace topic filter format is checked.
* For a variable that takes `true` or `false`, use `gmd-checkbox` with `false-value=""`. A checked box sends `true`, and an unchecked box sends nothing, so no filter is applied. Without `false-value=""`, an unchecked box sends `false` and filters on `false`.

```html
<gmd-select fieldKey="region" name="region" label="Regions" multiple searchable add-tag
  options="{#api.metadata['solace_param_region']}:EMEA,AMER,APAC"></gmd-select>

<gmd-input fieldKey="storeId" name="storeId" label="Store ID"></gmd-input>

<gmd-checkbox fieldKey="priority" name="priority" label="Priority orders only" false-value=""></gmd-checkbox>
```

{% hint style="warning" %}
Don't name a form field after a key that the federated API provider uses, such as `planId`, `consumerKey`, `registrationId`, or `accessRequestId`, or after a key of the API's server details. A subscription to a federated API that carries such a key, or a key that isn't a field of the API's subscription form, is rejected with a `400` error.
{% endhint %}

### Values a consumer can enter

Each value becomes one entry of the topic filter of its variable. Several values of one field are separated by commas.

* **No value**: when a field is empty, no filter is sent for its variable. The access is then the access the plan grants without a filter, as Solace defines it. For an `enum` variable, Solace can grant the values listed in the product at the time of the subscription only, so a value added later isn't covered. To take every value, including values that aren't listed, enter `*`.
* **Wildcard**: `*` is accepted only as the last character. `KA*` matches every value that starts with `KA`, and `*` alone matches every value of the level.
* **Format**: a value can't contain `/`, `>`, `!`, or a comma, and can't exceed 128 characters. Spaces around a value are removed. An empty value, such as after a trailing comma, isn't valid. `K*A` and `**` aren't valid.
* **Number of values**: a field can hold up to 128 values. A subscription with more values for one variable is rejected, so don't use **Select all** on a longer list.
* **Value outside the list**: a value that isn't in the product's list, for example because the list changed since the form was displayed, is sent as is. Solace decides the access it grants.

A value with an invalid format typed in a free field is accepted by the Developer Portal. The subscription is then rejected when it's validated, and the consumer sees the reason on the subscription details page. To help consumers, set a `pattern` that follows this format and still accepts `*` and values that end with `*`. On `gmd-input`, the server checks it too. On a `gmd-select` with `add-tag`, only the browser checks it. For more information, see [Subscription form feature overview](../../../secure-and-expose-apis/subscriptions/subscription-form-feature-overview.md).

### Change the values of a subscription

To use other values, the consumer closes the subscription, and then subscribes again with the new values. Solace accepts one access request per application on an Event API Product, so the consumer can't hold a second subscription with other values on the same product.

The values a consumer entered are kept when the subscription is accepted. After the subscription is accepted, an API publisher can change its metadata through the Management API, except the keys reserved for the provider. The application can change it only while the subscription is pending or rejected. A change made after the subscription is accepted isn't sent to Solace: the topic filters stay those of the approval.

### Guaranteed delivery and topic filters

{% hint style="info" %}
Topic filters narrow the messages Solace delivers to an application's queue. They do not control who can read that queue. Queues for guaranteed plans are created and secured by Solace Event Portal, not by Gravitee. Depending on your Solace broker configuration, other client usernames may be able to access them. To restrict access, review the non-owner permission of these queues in your Solace broker.
{% endhint %}

### Known limitations

* Client sessions that are already open keep their topics until they reconnect. This is how Solace applies a change of access.
* When several agents are connected to the same integration, APIM uses the capabilities of the agent that connected last. Upgrade every agent of an integration before consumers subscribe with values.
* During a rolling upgrade of APIM, an agent still connected to a node that isn't upgraded has no recorded capabilities, so its Solace subscriptions with values are rejected. Restart or reconnect the agent after the upgrade.
* For federated APIs of other providers, the values of the subscription form are stored with the subscription and aren't sent to the provider.

## Event API Product versions and subscriptions

### A new version keeps the plan and its subscriptions

The agent sends the Event API Product id with each plan. This id stays the same across the versions of the product. When a re-ingestion brings a new version of the product, APIM keeps the Gravitee plan and its subscriptions, and updates the plan name, description, and characteristics. This requires agent 2.5.0 or later. With an older agent, the plan of the previous version is kept with its subscriptions and marked as no longer found, and a new plan is created for the new version.

### A plan that a re-ingestion no longer finds

When a re-ingestion no longer finds a plan in Solace, APIM keeps the plan and every subscription on it, and marks the plan as no longer found in Solace. Nothing is closed, and the access granted in Solace isn't changed. The API primary owner is notified the first time the plan is marked.

* A marked plan takes no new subscription.
* When a later ingestion finds the plan again, the mark is removed.
* Once every subscription of a marked plan is closed or rejected, you can delete the plan.
* Closing a subscription from the Console, the Developer Portal, or the Management API still revokes the access in Solace.

The agent can send an existing plan with a type that APIM doesn't support, and the stored definition of a plan can be unreadable. In both cases, APIM keeps the plan as is, logs a warning, and leaves its subscriptions open.

### Solace accepts subscriptions to the latest version only

Solace accepts a new subscription only on the plan of the latest version of an Event API Product, which is the version with the highest number, drafts excluded, and only while that version is `RELEASED`. Existing subscriptions stay active after a new version is released.

With agent 2.8.1 or later, before it creates anything in Solace, the agent refuses a subscription that Solace would refuse. The consumer sees the reason on the subscription details page in the Developer Portal. When you approve a subscription by hand, the Console shows the reason.

| Situation | What happens | What to do |
|---|---|---|
| The latest version exposes the same event API. | The subscription goes to the plan of the latest version. No new ingestion is needed. | Nothing. |
| The latest version exposes another event API, or another version of it. | APIM ingests it as another API. A new subscription to the old API is rejected. The reason reads `The latest version X of Event API Product 'P' no longer offers this API. Solace accepts subscriptions to the latest version of a product only: subscribe to API 'A' version Y instead, after a new ingestion if APIM does not have it yet`. | Ingest the integration again if the new API isn't in APIM yet, and then subscribe to the new API. |
| The latest version is `DEPRECATED` or `RETIRED`. | The subscription is rejected. The reason reads `The latest version X of Event API Product 'P' is DEPRECATED. Solace accepts subscriptions to the latest version of a product only, and only while it is RELEASED: release a new version of the product, then subscribe again`, with `RETIRED` for a retired version. | Release a new version of the product, and then subscribe again. |

Just after a new version is released, Solace can refuse a subscription to its plan for a short time, and the subscription is rejected with the error Solace returned. Try again a little later.

## Set up federated mTLS

To let consumers connect to Solace brokers with a client certificate, see [Set up federated mTLS for Solace](solace-federated-mtls-setup.md).

## Migrate hand-managed certificate access

If your consumers already connect to a Solace broker with a client certificate, through client usernames created by hand, see [Migrate hand-managed certificate access to Solace federated mTLS](solace-migrate-certificate-subscriptions.md) before they subscribe to a federated mTLS plan.
