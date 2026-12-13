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

## Set up federated mTLS

To let consumers connect to Solace brokers with a client certificate, see [Set up federated mTLS for Solace](solace-federated-mtls-setup.md).

## Migrate hand-managed certificate access

If your consumers already connect to a Solace broker with a client certificate, through client usernames created by hand, see [Migrate hand-managed certificate access to Solace federated mTLS](solace-migrate-certificate-subscriptions.md) before they subscribe to a federated mTLS plan.
