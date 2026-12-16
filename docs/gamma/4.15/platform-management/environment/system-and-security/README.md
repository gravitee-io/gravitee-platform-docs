---
hidden: false
noIndex: false
description: The System & Security group of the Environment section holds primary owner mode, Access Management, API review, gateways, alerts, notifications, API health check, SMTP, CORS, API logging, metrics configuration, plan types, client registration, credentials, and audit.
---

# System & Security

The **System & Security** group of the **Environment** section holds the **Primary Owner Mode**, **Access Management**, **API Review**, **Gateways**, **Alerts**, **Notifications**, and **API Health Check** pages. It also holds the **SMTP**, **CORS**, **API Logging**, **Metrics configuration**, **Security Plan Types**, **Client Registration**, **Credentials**, and **Audit** pages.

* [**Manage credentials**](../../manage-credentials.md). Create, edit, and delete the credentials that modules reuse, and see where a credential is used.
* [**Manage environment secrets**](../../manage-environment-secrets.md). Create, rotate, list, and delete the secrets of an environment with the Management API.
* [**Configure the Gravitee secret provider**](../../configure-the-gravitee-secret-provider.md). Set the key encryption key and let the Gateway read Gravitee secrets.
* [**Configure primary owner mode**](../../configure-primary-owner-mode.md). Decide who can be the primary owner of an API or API Product in the environment, and set the mode for APIs and for API Products.
* [**Configure Access Management**](../../configure-access-management.md). Connect the Gamma console to a Gravitee Access Management instance, and recover from a lost connection or an expired token.
* [**Configure API Review**](../../configure-api-review.md). Turn on API Score and API Review for the environment, and add, edit, and delete the manual rules reviewers check.
* [**Monitor gateway instances**](../../monitor-gateway-instances.md). Read the status of a gateway instance, view its details, monitor its health metrics, and troubleshoot missing data.
* [**Configure environment alerts**](../../configure-environment-alerts.md). Create, edit, and delete alerts, and track their activity and history.
* [**Configure environment notifications**](../../configure-environment-notifications.md). Choose the events you see in the console, add an email or webhook notification, and edit or delete one.
* [**Monitor API health across an environment**](../../monitor-api-health-across-an-environment.md). Choose the window, read the report and the availability of each API, and open the dashboard of an API.
* [**Configure the SMTP mail server for an environment**](../../configure-environment-smtp.md). Set the mail server the environment uses, and reset its branded senders to the organization's.
* [**Configure CORS for the Developer Portal API**](../../configure-developer-portal-cors.md). Choose the origins, methods, and headers the environment's Developer Portal API accepts from a browser.
* [**Configure API logging**](../../configure-api-logging.md). Cap full logging, audit API logging, show the end user in exported logs, and set the message sampling defaults and limits.
* [**Configure additional metrics**](../../configure-additional-metrics.md). Label, describe, and hide the additional metrics of the environment, declare one before any request carries it, and delete its record.
* [**Configure Security Plan Types**](../../configure-security-plan-types.md). Change which plan security types are available to the APIs of the environment.
* [**Configure client registration**](../../configure-client-registration.md). Turn off default applications on first login, allow simple applications, turn on Dynamic Client Registration, choose the allowed application types, and add, edit, or delete a client registration provider.
* [**Configure OpenTelemetry tracing and logs**](../../configure-opentelemetry-tracing-and-logs.md). Configure the Gateway to export trace data, the Management API to read it, and an OpenTelemetry Collector between them.
* [**Save observability dashboards with the Gamma API**](../../save-observability-dashboards.md). List, create, read, update, and delete the dashboards of an environment over the Gamma API.
* [**Configure OpenAPI viewer**](../../configure-openapi-viewer.md). Choose which viewer the Gamma console and Developer Portal use to render OpenAPI specifications.

The environment audit trail is covered on [Review organization and environment audit logs](../../review-audit-logs.md). Environment secrets, the Gravitee secret provider, the OpenTelemetry pipeline, the dashboards API, and the OpenAPI viewer have no sidebar item and are listed here because they configure the environment.
