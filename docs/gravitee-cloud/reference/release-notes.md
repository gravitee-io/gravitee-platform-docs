---
description: New features in each Gravitee Cloud release, listed newest first by month. Browse the release notes for the changes that affect you.
---

# Release Notes

This section contains an overview of the new features in Gravitee Cloud's releases. For information about the releases, see the following articles:

## December 2026

<details>

<summary>2nd December</summary>

**Upgrade Cloud AM from 4.6 to a supported version**

You can now upgrade Cloud Access Management from version 4.6 to a supported version.

**Freeze a forced Gateway upgrade until a date**

You can freeze the forced upgrade of a Gravitee Hosted Gateway until a date you choose. While the freeze is active, the Gateway page shows when automatic upgrades resume.

</details>

## November 2026

<details>

<summary>18th November</summary>

**Self-hosted account creation**

You can now create self-hosted accounts.

**Kafka custom domains on multiple workers**

Kafka custom domains now work on Gateways that run on multiple workers.

**Gamma license tiers**

Gamma license tiers now count as the planet, galaxy, or universe tier they are named after. This applies to capacity, organization setup, and custom reporters.

**Shorter control-plane capacity alerts**

Control-plane capacity alerts are now shorter.

**SSO configuration fix**

A single invalid SSO configuration no longer breaks SSO for other accounts after an Access Management Gateway restart.

**Account-scoped endpoints**

Endpoints that include an account in the path now act only on the members, SSO configurations, tokens, nodes, and Designer models that belong to that account.

</details>

## October 2026

<details>

<summary>22nd October</summary>

**Access your environments from the Dashboard**

From the **Environments** section of the Gravitee Cloud **Dashboard**, open the APIM Console, the Developer Portal, or, when your account has access to Gamma, the Gamma console of an environment. Each one opens in a new browser tab. On a trial account, the **Dashboard** also shows how many days remain in your enterprise trial.

For more information, see [Access your environments](../getting-started/access-your-environments.md).

</details>

<details>

<summary>14th October</summary>

**New sign-in experience**

The Gravitee Cloud sign-in, sign-up, Company SSO, and password reset pages have a new design. When your email address is linked to more than one account, you now choose the account to open on the **Select an account** page. Search your accounts there, or filter them by type.

For more information about signing in, see [Sign in to Gravitee Cloud](../getting-started/sign-in-to-gravitee-cloud.md).

</details>

## September 2026

<details>

<summary>23rd September</summary>

**OpenTelemetry reporter for Gravitee Hosted Gateways**

You can now create an OpenTelemetry reporter in Gravitee Cloud and link it to your Gravitee Hosted Gateways. The reporter sends traces, and optionally request and response logs, to your own OpenTelemetry collector over gRPC or HTTP. Optional headers, extra attributes, TLS, and a proxy are available for the traces. Each v4 API opts in to OpenTelemetry in its own settings in APIM.

For more information about how to create an OpenTelemetry reporter, see [Create an OpenTelemetry reporter](../guides/configure-custom-reporters/create-an-opentelemetry-reporter.md).

</details>

<details>

<summary>14th September</summary>

**Datadog reporter for Gravitee Hosted Gateways**

You can now create a Datadog reporter in Gravitee Cloud and link it to your Gravitee Hosted Gateways. The reporter sends the logs and metrics that you select to your Datadog site, with optional custom tags and an optional proxy. Activate, deactivate, update, or delete the reporter from the **Custom Reporters** settings, and check its deployment status for each Gateway.

For more information about how to create a Datadog reporter, see [Create a Datadog reporter](../guides/configure-custom-reporters/create-a-datadog-reporter.md).

</details>

## August 2026

<details>

<summary>5th August</summary>

**Custom domains for native Kafka APIs**

Gravitee Hosted Gateways now support Kafka custom domains. Add a Kafka custom domain to a Gateway to expose its native Kafka APIs on a host you own, instead of only the default Gravitee Kafka domain. Gravitee provisions the DNS entry, shows the two CNAME records to create at your registrar, and issues the wildcard TLS certificate through an ACME DNS-01 delegation.

For more information about how to configure a Kafka custom domain, see [custom-domains.md](../guides/custom-domains.md "mention").

</details>

## June 2026

<details>

<summary>15th June</summary>

**Filters for the Gateways list**

You can now filter the Gateways list on the Gravitee Cloud Dashboard by the Configuration, Provider, Region, Version, Environment, and Status columns. Select several values per column, and combine filters across columns. Your selections are saved in your browser and stay applied when you come back to the Dashboard.

For more information about filtering the Gateways list, see [filter-the-gateways-list.md](../guides/filter-the-gateways-list.md "mention").

</details>

## April 2026&#x20;

<details>

<summary>16th April</summary>

**Alert Engine available in Gravitee Cloud**

You can now configure Alert Engine in Gravitee Cloud. With this feature, you can ensure your APIs function efficiently with real-time monitoring, track performance, and get instant alerts so you can resolve downtime.

For more information about Alert Engine, see [Introduction to Alert Engine](../../apim/4.11/alert-engine/README.md).

</details>

## February 2026&#x20;

<details>

<summary>26th February</summary>

**Configure custom domains for SaaS Gateways**

You can now configure custom domains for your SaaS Gateways. With this feature, you can route API traffic through your own domain, for example, `dev.gravitee.io` , instead of the default Gravitee gateway URL.&#x20;

For more information about how to configure a custom domain for your SaaS Gateway, see [custom-domains.md](../guides/custom-domains.md "mention").

</details>

<details>

<summary>11th February </summary>

**Deploy a SaaS Gateway in Amazon Web Services (AWS) ap-southeast-2**

You can now deploy a SaaS Gateway in Amazon Web Services (AWS) in APAC, `ap-southeast-2`.&#x20;

For more information about Gateway providers and the available regions for each provider, see [geography-and-provider-support.md](geography-and-provider-support.md "mention").

</details>

<details>

<summary>5th February </summary>

**GCP Private Network**

You can now create a private network for SaaS Gateways deployed in the Google Cloud Platform (GCP). This service lets you connect to upstream services without exposing traffic to the public internet.

For more information about Gateway providers and the available regions for each provider, see [geography-and-provider-support.md](geography-and-provider-support.md "mention").

</details>

## December 2025

<details>

<summary>18 December </summary>

**Promote APIs**

You can now promote V4 APIs from one environment to another environment. For example, Staging to Production. For more information about promoting APIs, see [Promote APIs.](https://documentation.gravitee.io/apim/create-and-configure-apis/create-apis/promote-apis)

**V4 APIs are default in API Designer**&#x20;

In API Designer, V4 APIs are now the default API type when you create an API. For more information about creating an API with the API Designer, see [API Designer](https://app.gitbook.com/o/8qli0UVuPJ39JJdq9ebZ/s/ePLkAjjF4tUASuMeIrXC/ "mention").



</details>

## November 2025

<details>

<summary>19 November </summary>

**Delete SaaS Gateways and environments**

You can now delete SaaS Gateways and environments, including the default environments. For more information about deleting Gateways and environments, see [delete-a-gravitee-hosted-gateway.md](../guides/gravitee-hosted-gateways/delete-a-gravitee-hosted-gateway.md "mention").

</details>

## October 2025

<details>

<summary>17th October </summary>

**Deploy a SaaS Gateway in Google Cloud Platform (GCP)**

You can now deploy a SaaS Gateway in Google Cloud Platform (GCP). You can deploy the Gateway in the following regions:&#x20;

* US: `us-central1`.
* EU: `europe-west3`
* APAC: `asia-southeast1`.

For more information about Gateway providers and the available regions for each provider, see [geography-and-provider-support.md](geography-and-provider-support.md "mention").

</details>

<details>

<summary>14 October</summary>

**Deploy SaaS Gateways with multiple provides and in multiple regions**

You can now deploy your SaaS Gateways with multiple provider and in multiple regions. For more information about deploying your SaaS Gateways, see [gravitee-hosted-gateways](../guides/gravitee-hosted-gateways/ "mention").

</details>

## July 2025

<details>

<summary>28th July</summary>

**Deploy a SaaS Gateway in AWS**

You can now deploy a SaaS Gateway in AWS. You can deploy a Gateway only in `us-east-1`. For more information about Gateway providers and the available regions for each provider, see [geography-and-provider-support.md](geography-and-provider-support.md "mention").

</details>

## May 2025

<details>

<summary>21st May</summary>

**Retrieve user info from the token or `userInfo` endpoint**&#x20;

You can now retrieve a user's profile information from either the token or the `userInfo` endpoint. For more information about retrieving a user's profile information, see [configure-sso.md](../guides/configure-sso.md "mention").

</details>

<details>

<summary>15th May</summary>

**Adding Environments**

You can now request more environments in Gravitee Cloud to map out your specific organization. For more information about linking additional environments to your account, contact Gravitee. To learn more about how to add a new environment after it is linked, see [add-environments.md](../guides/add-environments.md "mention").

</details>

## April 2025

<details>

<summary>29th April</summary>

You can now configure Custom Domains for Gravitee-hosted Gateways and the Developer Portal. This feature lets you personalize your infrastructure URLs with your own domain names to provide a consistent branded experience across your entire API ecosystem.

To set up a Custom Domain, select the Gravitee-hosted Gateway you want to personalize from your Dashboard, and then enter your information in the Custom Domain section. You can reset your Custom Domain configuration if needed.

For more information, see the [Custom Domains](../guides/custom-domains.md) documentation.

</details>

## November 2024

<details>

<summary>6th November</summary>

**Cloud Hosted Gateways**

Gravitee Cloud API Management now offers **Cloud Hosted Gateways**. With Cloud Hosted Gateways, Gravitee takes care of the setup and maintenance for your gateway environments, allowing you to focus on managing your APIs effortlessly.

**Key benefits include:**

* **Automatic Configuration & Scaling**: Gravitee automatically configures and scales gateways in high availability setups, delivering the compute power and resources needed based on your subscription tier.
* **Managed Upgrades**: Gravitee provides automatic patch upgrades, with self-serve feature upgrades available for enhanced control.
* **Dedicated Environments**: Each Cloud hosted gateway is dedicated to an API Management environment of your choice, for example Production, Test, or Development, ensuring isolation and security across environments.

Deploying a Cloud Hosted Gateway takes just a few minutes. Simply navigate to your Gravitee Cloud Dashboard, select your environment to deploy Cloud hosted gateways for, and Gravitee will handle the rest!

[Read more about deploying Cloud Hosted Gateways here](../guides/gravitee-hosted-gateways/README.md)

</details>

## September 2024

<details>

<summary>28th September</summary>

**Hybrid Gateways**

You can now, in a simple self-serve, manned deploy self-hosted hybrid gateways to your Gravitee Cloud API Management environments.\
\
Configuration will be synced securely from Cloud Gate components, and transactional analytics data will be sent from the gateway to your dedicated analytics index. So it can be viewed in detail in the API Management Control Plane Dashboard.\
\
Read more about the feature [here](https://app.gitbook.com/s/bGmDEarvnV52XdcOiV8o/hybrid-installation-and-configuration-guides).

</details>
