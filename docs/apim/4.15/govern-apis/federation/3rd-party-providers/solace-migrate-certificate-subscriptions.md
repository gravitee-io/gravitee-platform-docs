---
description: Move a client that connects to a Solace broker with a hand-managed client certificate to a federated mTLS subscription in API Management 4.15.
---

# Migrate hand-managed certificate access to Solace federated mTLS

## Overview

This guide explains how to move a consumer to a federated mTLS subscription managed by Gravitee. It applies to a consumer that already connects to a Solace broker with a client certificate, through a client username that a broker administrator created by hand.

When a federated mTLS subscription is approved, Gravitee sends the Common Name (CN) of the application's client certificate to Solace Event Portal. Event Portal then creates a client username equal to that CN on each Message VPN of the Event API Product. The consumer's existing client username has the same name, so the hand-made username must be gone before the CN reaches Solace.

The only supported order is the following: the broker administrator deletes the hand-made client username, and then the consumer's subscription is approved. The consumer has no broker access from that deletion until the new access is live. The steps below keep that interruption short.

{% hint style="warning" %}
Gravitee does not look at the client usernames that already exist on your brokers. If a client username equal to the CN still exists on a Message VPN when the subscription is approved, nothing stops the approval, and Event Portal takes that username over:

* Its permissions are replaced by the permissions of the Event API Product.
* It is deleted when the application's last access on that Message VPN is removed, for example when the subscription is closed.

Taking over an existing client username is not a supported way to migrate. The permissions change at once with no step to compare them, and Gravitee cannot tell that the take-over happened.
{% endhint %}

## Prerequisites

Before you migrate a consumer, complete the following steps:

* Install API Management 4.15 or later, and a Solace federation agent that supports federated mTLS plans.
* Make sure that the Event API Product offers a federated mTLS plan in Gravitee.
* Make sure that every Message VPN of the product uses the certificate CN as the client username source. This is the Solace default.
* Make sure that the CN of the consumer's certificate is 8 to 64 characters long and contains only letters, digits, underscores (`_`), and hyphens (`-`). Event Portal refuses other values, including a CN that contains dots or `@`. A certificate whose CN does not fit this format cannot be used on a federated mTLS plan, so the consumer needs a new certificate first.
* List the client usernames that were created by hand on each Message VPN of the product, with their ACL profiles and the consumers that use them. Migrate them one consumer at a time.

## Prepare the migration

Complete these steps before the day of the cut-over. None of them change the consumer's current access.

1. In Solace, read the ACL profile of the hand-made client username. Compare its permissions with the permissions of the Event API Product. The old ACL profile is not carried over: after the migration, the consumer gets the product's permissions only. Resolve any difference before you continue.
2. Ask the consumer to add the client certificate to their application in Gravitee. Use the certificate whose CN equals the hand-made client username. For more information, see [Create and manage mTLS certificates](../../../developer-portal/new-developer-portal/creating-and-managing-mtls-certificates-application-owner-guide.md) and [mTLS certificate management for applications](../../../secure-and-expose-apis/applications/mtls-certificate-management-for-applications-overview-and-concepts.md).
3. Agree on a time for the cut-over with the consumer, the broker administrator, and the API owner who approves subscriptions to the plan.

## Migrate the consumer

On the agreed time, complete the following steps in this order:

1.  On every Message VPN of the product, Solace Cloud or self-hosted, the broker administrator deletes the hand-made client username, and checks that no other client username equal to the CN exists.

    From this point, the consumer has no broker access until the new access is live.
2. The broker administrator records the time of each deletion. This record shows that the migration followed this order, and it lets you measure how long the consumer had no access. A migration with no recorded deletion before the approval cannot be told apart from a take-over.
3. In the New Developer Portal, the consumer subscribes to the federated mTLS plan with the application that holds the certificate.
4.  On a plan with manual validation, the API owner approves the subscription at once.

    On a plan with automatic validation, the subscription is approved as soon as the consumer subscribes, and the CN is sent to Solace at once. This is why the deletion in step 1 must come before the consumer subscribes.

## Verification

The migration is complete when the subscription's Solace access status shows **Granted**. In API Management 4.15, read this status on the subscription through the Management API. The consumer can then connect to the broker with the same certificate. Check that the consumer's clients publish and subscribe as before, with the permissions of the Event API Product.

## Check client usernames before every CN that reaches Solace

The broker administrator's check is the only protection against a take-over. Repeat it each time Gravitee sends a CN to Solace, not only during a migration. For the full setup, see [Set up federated mTLS for Solace](solace-federated-mtls-setup.md).

* **Before a subscription is approved.** On a plan with manual validation, the API owners are notified of the CN and its Message VPNs when the subscription is created. The Management API also returns both on the pending subscription, since the console's approval screen shows neither. The API owner passes them to the broker administrator and approves only after the check.
* **Before a Recreate in Solace.** In API Management 4.15, Recreate in Solace is a Management API action. It sends the subscription's CN again, with no approval step and no notification. It sends it to the Message VPNs of the product as they are at that time, including Message VPNs added to the product since the approval. A client username equal to the CN on one of those Message VPNs is taken over in the same way.

## Renew a certificate after the migration

A renewed certificate that keeps the same CN needs no action in Solace. Add it to the application in Gravitee as usual.

A certificate with a new CN is refused while the application has a federated mTLS subscription. A new CN reaches Solace only through a new subscription, which goes through the plan's approval step and the check described above.
