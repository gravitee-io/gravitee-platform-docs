---
description: Prepare Solace brokers for federated mTLS plans in API Management 4.15, and check broker client usernames before a certificate CN reaches Solace.
---

# Set up federated mTLS for Solace

## Overview

A federated mTLS plan lets a consumer connect to a Solace broker with a client certificate. When a subscription to the plan is approved, Gravitee sends the Common Name (CN) of the application's client certificate to Solace Event Portal. Event Portal then creates a client username equal to that CN on each Message VPN of the Event API Product, with the product's permissions. The consumer's client presents the certificate, and the broker maps it to that client username.

This page lists what the broker administrator sets up on every Message VPN before you offer a federated mTLS plan. It also describes the check the broker administrator runs before each CN reaches Solace.

## Configure each Message VPN

Apply the following settings on every Message VPN of each Event API Product that offers a federated mTLS plan:

* **Client certificate authentication is enabled.**
* **The username source is the certificate CN.** Gravitee supports this value only, for the following reasons:
  * It is the Solace default, on Solace Cloud and on self-hosted brokers.
  * The only other username source that Solace Cloud offers is the SAN UPN (`user@domain`). It contains `@` and dots, which Event Portal refuses in a credential. Event Portal accepts 8 to 64 characters of letters, digits, underscores (`_`), and hyphens (`-`).
  * A renewed certificate that keeps the same CN gives the same client username, so a renewal changes nothing in Solace.
  * The certificate thumbprint changes at every renewal. Solace Cloud does not offer it.
* **The consumers' certificate authority (CA) is trusted.** The broker's trusted certificate authorities are the only check of who issued a certificate. Gravitee does not check the issuer.
* **Basic authentication is disabled.** Event Portal generates a password for each credential that Gravitee creates. Gravitee never hands this password out, but while basic authentication is enabled, the broker accepts it. Disabling basic authentication affects every client of the Message VPN, so consider a Message VPN dedicated to certificate consumers.

## Certificate-only access

Gravitee offers a federated mTLS plan only when basic authentication is disabled on every broker of the product.

* **Solace Cloud brokers.** The federation agent reads the basic authentication setting of each Message VPN at connect and at every status sync. It reads the setting from the broker's management endpoint (SEMP over TLS), with the read-only management credential that Solace Cloud returns for the service. It uses this credential for that read only and never stores or logs it. While basic authentication is enabled on one of the product's brokers, or the setting cannot be read, the mTLS plan is hidden from new subscriptions, and mTLS approvals and Recreate in Solace wait until a read finds it disabled. Existing subscriptions are not changed, and the product's API owners are notified.
* **Self-hosted brokers.** Gravitee cannot read this setting on a self-hosted broker. There, disabling basic authentication is a prerequisite that you confirm and the broker administrator carries out. Until an environment admin [declares the broker self-hosted](#declare-a-self-hosted-broker), a product with a self-hosted broker is held like a product whose broker cannot be read.

### Network access to the broker management port

Open a network flow from the federation agent to the secured management port of each broker of the products that offer a federated mTLS plan. On Solace Cloud, this port is 943 by default. The agent takes the host and port from the service's connection endpoints in Solace Cloud, so a custom management port also works. The agent sends read-only requests on this port only, and never connects to a messaging port.

{% hint style="info" %}
When the agent can reach the management port, a change to basic authentication made in Broker Manager is seen at the next status sync.
{% endhint %}

When the agent cannot reach the management port, for example because the broker has a private management endpoint only or a firewall blocks the flow, or when the broker answers with an error, the agent falls back to the value that Solace Mission Control returns. The agent log records the fallback for each broker.

The agent waits at most 5 seconds for each broker's management endpoint before it falls back. To change this bound, set `brokerManagementTimeout`, in milliseconds, in the provider configuration of the agent, next to `authToken` and `url`. A value that is missing or not a positive number keeps 5 seconds, and a value above 10000 is lowered to 10 seconds, with a warning in the agent log.

When a broker's management endpoint cannot be reached or does not answer in time, the agent does not try it again for 30 minutes and uses the Mission Control value in the meantime. A broker that answers with an error is tried again at the next status sync.

* Docker Compose:

    ```yaml
    - gravitee_integration_providers_0_configuration_brokerManagementTimeout=5000
    ```
* Helm, under `providers[].configuration`:

    ```yaml
    configuration:
      authToken: [your-solace-token]
      url: https://apim-production-api.solace.cloud/api/v2/apim
      brokerManagementTimeout: 5000
    ```

{% hint style="warning" %}
Mission Control can take from a few minutes to several hours to follow a change made in Broker Manager, and until it does, Gravitee uses the previous value. Without access to the management port, after you turn basic authentication off, the product stays held until Mission Control shows the new value. After you turn it back on, Gravitee can keep offering the mTLS plan and approving mTLS subscriptions for that time.
{% endhint %}

## Check client usernames before each CN reaches Solace

Gravitee does not look at the client usernames that already exist on your brokers. When a client username equal to the CN already exists on a Message VPN, created outside Event Portal, Event Portal takes it over when Gravitee sends that CN:

* Its permissions are replaced by the permissions of the Event API Product.
* It is deleted when the application's last access on that Message VPN is removed, for example when the subscription is closed.

Gravitee cannot see that a take-over happened. The broker administrator's check is the only protection. The broker administrator runs it on every broker, Solace Cloud or self-hosted. On each of the product's Message VPNs, they check that no client username equal to the subscriber's CN exists outside Gravitee. The check comes before each approval, and before the consumer subscribes on a plan with automatic validation.

### Plans with manual validation

1. When a consumer subscribes, the API owners are notified of the CN and of the Message VPNs that it will reach. In API Management 4.15, the APIM Console shows both on the subscription's page and in the approval dialog, with the last known basic authentication setting of each Message VPN and, when the approval is on hold, the reason. The Management API returns the same information on the pending subscription. When Gravitee cannot load part of it, the Console says so and you can still approve.
2. The API owner passes the CN and the Message VPNs to the broker administrator.
3. The broker administrator checks each Message VPN for a client username equal to the CN.
4. The API owner approves the subscription only after the check.

### Plans with automatic validation

The subscription is approved as soon as the consumer subscribes, and the CN is sent to Solace at once. Nobody can check a single CN in time. Offer automatic validation only on Message VPNs that meet one of these prerequisites:

* The Message VPN holds no client username created outside Event Portal.
* You accept that Event Portal takes over a client username equal to a subscriber's CN.

### Message VPNs that hold client usernames created outside Event Portal

Offering a federated mTLS plan on a Message VPN that holds client usernames created outside Event Portal means that you accept the take-over risk. This includes the default `solace-cloud-client` username of a Solace Cloud service, whose name fits the CN format. Any consumer can trigger a take-over, by mistake or on purpose, with a certificate whose CN is the name of such a username. Gravitee records no acceptance of this risk.

To move consumers that already use a client username created by hand, see [Migrate hand-managed certificate access to Solace federated mTLS](solace-migrate-certificate-subscriptions.md).

### Recreate in Solace

Recreate in Solace sends a subscription's CN again, with no approval step and no new notification. In API Management 4.15, you start it from the subscription's page in the APIM Console, or with the Management API. The Console asks you to confirm, and shows the CN and the Message VPNs that it could load. When the recreation is on hold, the page shows the reason and the date. It sends the CN to the product's Message VPNs as they are at that time, which can include a Message VPN added to the product since the approval. Run the same check before each Recreate in Solace. A client username equal to the CN on one of those Message VPNs is taken over in the same way.

## See the Solace side of a subscription in the Console

In API Management 4.15, the subscription list of a Solace API in the APIM Console has a **Solace access** column. It shows the access status in Solace and when Gravitee last read it. Open a subscription to see an explanation of each warning. For an mTLS subscription, the page also shows the application's certificates and whether Solace confirmed the client username. When Gravitee cannot load this information, the Console says so.

When the end date of a subscription passes, Gravitee closes it only after Solace confirms that the access is removed. If the close is refused, for example because the agent is stopped, the subscription stays accepted and its page shows **Expired: Solace access still live** with the reason. The API owner and the application owner are notified once. Gravitee tries again after each status sync. If Solace reports the access as not found, Gravitee does not close the subscription by itself.

If Solace had already rejected or revoked an access before you upgraded to 4.15, the subscription shows **Rejected or revoked in Solace before upgrade**. Gravitee does not close it by itself. After you check it, select **Dismiss flag** and enter a reason, which is kept in the audit log. The subscription keeps its status.

When Solace closed a subscription, its page offers **Release**: Gravitee stops watching the access, and the agent deletes it from Solace at its next status sync. Before you close or release an mTLS subscription, or close its plan, the Console says that the broker client username can be deleted. Anything else that uses this username on the same Message VPN then loses access, so check the broker first.

## Read the certificates of an application in the Console

In API Management 4.15, the certificate list of an application in the APIM Console shows two sets of dates. **Active in Gravitee** is the period that you set in Gravitee. **Certificate expiry (X.509)** is the expiry date in the certificate itself. The broker checks only the X.509 expiry.

The broker sees only the CN of a certificate. When you delete a certificate while another active certificate of the application has the same CN, the broker accepts the deleted certificate until its X.509 expiry. If the application has a federated mTLS subscription, the Console then shows a warning. To block the deleted certificate, close the subscription, or revoke the certificate at its CA with OCSP checking on the broker.

## See what is stuck on a Solace integration in the Console

In API Management 4.15, the page of a Solace integration in the APIM Console has a **Solace state** card. It shows:

* The state of the agent: whether it supports mTLS, whether the integration is on hold and why, sync errors, and the age of the oldest status read. **Token refused** means that Solace does not accept the agent's token. Give the agent a valid token. The message goes away when Solace accepts a call of the agent again.
* The plans that no longer exist in Solace, the mTLS subscriptions that have been waiting for too long, and the access that is still to be removed from Solace.
* The access requests that only a person can remove, with their last state in Solace. They belong to subscriptions that were closed without a confirmation from Solace, for example with an agent older than 4.15. Remove them in Event Portal. Gravitee stops listing an access request when Solace no longer has it, or reports it as rejected or revoked. When Gravitee could not confirm that an access request belongs to the subscription, an environment administrator who can update integrations can select **Dismiss** to stop watching it. Nothing is removed in Solace.
* The number of expired subscriptions whose access has still been live in Solace for more than one hour.
* The certificate-only access of each product on each Message VPN, with the approvals on hold.
* The CNs reserved in the Solace organization, with the application that holds each one, and the OAuth2 client IDs that begin with the reserved prefix. The Console does not name an application that you cannot see.

When Gravitee cannot load part of this information, the card says so and still shows the rest.

### Release a CN

A CN stays reserved for its application after the subscription is closed. To let another application use it, select **Release CN** next to the CN. The action is available to environment administrators who can update integrations. The confirmation shows the CN, its holder, and the latest expiry date of its certificates. A certificate with this CN that is still valid gets the broker permissions of the next application that uses the CN, so check the expiry date first.

### Declare a self-hosted broker

Solace Cloud does not know a self-hosted broker, so Gravitee cannot check certificate-only access on it, and the mTLS approvals of its products stay on hold. To lift the hold, select **Declare self-hosted** next to the broker. The action is available to environment administrators who can update integrations.

Before you declare a broker, disable basic authentication on its Message VPN: Gravitee does not check it. The form asks for a written acceptance of this risk, which is stored as you type it.

The card then lists each declaration with its author, date, and acceptance, and counts the products declared self-hosted. To check the broker again, select **Withdraw**. Gravitee drops a declaration when the broker resolves in Solace Cloud. The page of an mTLS plan says when certificate-only access is not checked on all of its brokers.

## Archive or delete when access may remain in Solace

In API Management 4.15, you can archive an application, or delete a Solace API, a plan, or the APIs of an integration from the APIM Console even when access may remain in Solace. After you confirm the action, the Console shows a second dialog with a warning and the access to remove in Solace. Select **Continue anyway** to run the action. If you cancel, nothing changes.

When the action ends, the Console shows what remains until you dismiss it: the access requests to remove in Solace, and the Message VPNs where a client username may be deleted. For the APIs of an integration, it also lists the APIs that were not deleted, with the reason.

You can delete a plan that no longer exists in Solace from the plan list of the API, after all of its subscriptions have ended. Its subscriptions are deleted with it.

If Solace cannot confirm that a subscription is closed, the action is refused and the Console shows the reason. When you archive an application or delete the APIs of an integration, the Console then offers **Close in Gravitee only** to users who have the permission described in the next section.

### Close in Gravitee only

In API Management 4.15, you can close a federated subscription in Gravitee when the provider cannot confirm the close. This action requires the update right on the `FEDERATED_SUBSCRIPTION` environment permission, in addition to the update right on the subscriptions of the API. Organization and environment administrators have it by default. To give it to other users, add it to an environment role.

1. Open the subscription, and then select **Close in Gravitee only**. Gravitee checks that this close is allowed. If it is not, the Console shows the reason and nothing changes.
2. Read the warning and the access requests to remove in the provider, and then select **Close in Gravitee only** to confirm.
3. Remove the listed access requests in the provider. The list stays on the page until you select **Dismiss list**.

{% hint style="warning" %}
Gravitee does not remove the access in the provider. The application can keep using it until you remove it there.
{% endhint %}
