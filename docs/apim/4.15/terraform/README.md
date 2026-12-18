---
description: Terraform manages your API Management 4.14 infrastructure from configuration files. Check the compatibility matrix before you start.
---

# Terraform

Terraform lets you use configuration files to build and manage your infrastructure. Starting with Gravitee 4.8, local installations of Gravitee support Terraform for an Infrastructure as Code (IaC) approach to API management. This enables users to automate and version control Gravitee APIs.

You can use Terraform to interface with Gravitee much like the Gravitee Kubernetes Operator (GKO). The CI/CD logic that calls the Gravitee Management API (mAPI) and verifies that your API was created is generated automatically. This is especially useful if you want to update many APIs, or if you need to ensure that APIs across multiple environments are identical.

The Gravitee Terraform Provider is an open source plugin that is publicly available for download from the Terraform Registry. You can use the provider to create and configure Gravitee components, which Terraform refers to as resources. Examples of Terraform resources in Gravitee are v4 APIs, Shared Policy Groups, Applications, and Subscriptions.

Terraform configuration files are written in HashiCorp Configuration Language (HCL). They define the properties of providers and resources, which Terraform stores as the desired state of the system. When you update a configuration file, Terraform detects the changes to your resources and applies them automatically.

Click on the cards below to learn more about Gravitee's Terraform provider. If you are familiar with Terraform, you can visit the [Gravitee "apim" Terraform Registry documentation](https://registry.terraform.io/providers/gravitee-io/apim/latest/docs/guides/setup) to get started.

{% hint style="info" %}
Users of OpenTofu can use the APIM provider as well: [https://search.opentofu.org/provider/gravitee-io/apim/latest](https://search.opentofu.org/provider/gravitee-io/apim/latest)
{% endhint %}

## Compatibility matrix

{% hint style="info" %}
Terraform relies on Automation API. On premise Helm Charts users need to configure ingress configuration for `api.ingress.automation`  when using Terraform.

You need to:

* enable it
* configure `hosts` & `tls`
{% endhint %}

| Provider version | APIM version                                                                 | Terraform/OpenTofu qualified versions | Support     |
| ---------------- | ---------------------------------------------------------------------------- | ------------------------------------- | ----------- |
| 1.3.x            | <p>4.14.x<br><sub><em>(4.13.x and earlier without the Authorization Management resources and the new MCP proxy settings)</em></sub></p> | 1.9+ latest / latest                  | Gravitee    |
| 1.2.x            | <p>4.13.x<br><sub><em>(4.12.x and below without the New Developer Portal resources)</em></sub></p> | 1.9+ latest / latest                  | Gravitee    |
| 1.1.x            | <p>4.13.x<br><sub><em>(4.12.x and below without the MCP resources and the new group settings)</em></sub></p> | 1.9+ latest / latest                  | Gravitee    |
| 1.0.x            | <p>4.12.x<br><sub><em>(4.11.x and below without new features)</em></sub></p> | 1.9+ latest / latest                  | Gravitee    |
| 0.5.x            | <p>4.11.x<br><sub><em>(4.10.x / 4.9.x without new features)</em></sub></p>   | 1.9 + latest / latest                 | Best effort |
| 0.4.x            | 4.10.x / 4.9.x                                                               | 1.10 to latest / latest               | Best effort |
| 0.3.x            | 4.9.x / 4.10.x                                                               | 1.10 to latest / latest               | Best effort |
| ~~0.2.x~~        | ~~4.8.x~~                                                                    | ~~1.10 to 1.12 / not supported~~      | No support  |

<table data-view="cards"><thead><tr><th data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><a href="quick-start-guide.md">quick-start-guide.md</a></td><td></td></tr><tr><td><a href="example-resource-configurations.md">example-resource-configurations.md</a></td><td></td></tr></tbody></table>
