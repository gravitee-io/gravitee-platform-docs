---
description: Every patch release in the Gravitee Kubernetes Operator 4.12 series, newest first, with any fixes it shipped. Browse the full changelog.
---

# GKO 4.12.x

## Gravitee Kubernetes Operator 4.12.46 - December 18, 2026

There is nothing new in versions 4.12.45 and 4.12.46.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.44 - December 16, 2026

There is nothing new in versions 4.12.39, 4.12.40, 4.12.41, 4.12.42, 4.12.43 and 4.12.44.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.38 - December 16, 2026
    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * PortalListing fails to find an API deployed before GKO 4.12 [#12168](https://github.com/gravitee-io/issues/issues/12168)

  **Others**

  * GKO admission slows with API count and OOMs on bulk apply [#12174](https://github.com/gravitee-io/issues/issues/12174)

</details>


## Gravitee Kubernetes Operator 4.12.37 - December 8, 2026

There is nothing new in versions 4.12.36 and 4.12.37.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.35 - December 4, 2026

> Version 4.12.34 ships the same changes. It was generated to keep the kubernetes operator in sync with other gravitee products.

    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * ApiV4Definitions that GKO 4.11 synced fail on GKO 4.12+ against the Automation API [#12095](https://github.com/gravitee-io/issues/issues/12095)
  * GKO crashes on every sync when a Gravitee Cloud ManagementContext has no auth section [#12082](https://github.com/gravitee-io/issues/issues/12082)
  * GKO: Updating Subscription spec.metadata fails with “plan cannot be changed” when the API and Application are UUID-managed [#12036](https://github.com/gravitee-io/issues/issues/12036)
  * Admission evaluates [[ ]] templates twice when a resource has a contextRef, so literal brackets cannot be published [#11951](https://github.com/gravitee-io/issues/issues/11951)

  **Others**

  * CRD export lowercases plan keys, causing GKO to replace existing plans and close their subscriptions [#12067](https://github.com/gravitee-io/issues/issues/12067)
  * ApiV4Definition status.plans has empty plan ids when the API is tracked by HRID (GKO 4.12+) [#12026](https://github.com/gravitee-io/issues/issues/12026)

</details>


## Gravitee Kubernetes Operator 4.12.33 - November 30, 2026

There is nothing new in version 4.12.33.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.32 - November 30, 2026

There is nothing new in version 4.12.32.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.31 - November 30, 2026

There is nothing new in version 4.12.31.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.30 - November 26, 2026

There is nothing new in version 4.12.30.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.29 - November 25, 2026

There is nothing new in version 4.12.29.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.28 - November 23, 2026

There is nothing new in version 4.12.28.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.27 - November 18, 2026

There is nothing new in version 4.12.27.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.26 - November 3, 2026

There is nothing new in version 4.12.26.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.25 - October 26, 2026

There is nothing new in version 4.12.25.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.24 - October 26, 2026

There is nothing new in version 4.12.24.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.23 - October 26, 2026

There is nothing new in version 4.12.23.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.22 - October 15, 2026
    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * Subscription admission webhook compares ManagementContext names instead of resolved environment, blocking valid cross-context subscriptions [#11647](https://github.com/gravitee-io/issues/issues/11647)

  **Others**

  * GKO 4.12: 64-character label validation blocks ApiV4Definition [#11838](https://github.com/gravitee-io/issues/issues/11838)

</details>


## Gravitee Kubernetes Operator 4.12.21 - October 6, 2026
    
<details>
<summary>Improvements</summary>

  **Others**

  * Missing properties from APIM [#11723](https://github.com/gravitee-io/issues/issues/11723)

</details>


## Gravitee Kubernetes Operator 4.12.20 - September 24, 2026

There is nothing new in version 4.12.20.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.19 - September 10, 2026
    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * Cron Schedule Not Validated by GKO [#11766](https://github.com/gravitee-io/issues/issues/11766)

</details>


## Gravitee Kubernetes Operator 4.12.18 - September 2, 2026
    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * GKO Enquiry related to Dotted metadata.name on a Subscription reconciles on GKO 4.11.19 but fails on 4.12.10. from akhil.kumar@graviteesource.com [#11769](https://github.com/gravitee-io/issues/issues/11769)
  * The GKO admission webhook for ApiV4Definition does not check that an endpoint set to inherit configuration [#11747](https://github.com/gravitee-io/issues/issues/11747)

</details>


## Gravitee Kubernetes Operator 4.12.17 - August 24, 2026

There is nothing new in version 4.12.17.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.16 - August 20, 2026

There is nothing new in version 4.12.16.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.15 - August 12, 2026
    
<details>
<summary>Bug fixes</summary>

  **Others**

  * GKO webhook timeout should follow the httpClient timeout [#11720](https://github.com/gravitee-io/issues/issues/11720)

</details>


<details>
<summary>Improvements</summary>

  **Others**

  * GKO docs - document a webhook request roundtrip so that trouble shooting is easier [#11721](https://github.com/gravitee-io/issues/issues/11721)

</details>


## Gravitee Kubernetes Operator 4.12.14 - August 11, 2026

There is nothing new in version 4.12.14.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.13 - August 11, 2026

There is nothing new in version 4.12.13.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.12 - August 11, 2026

There is nothing new in version 4.12.12.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.11 - August 11, 2026

There is nothing new in version 4.12.11.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.10 - July 22, 2026

There is nothing new in version 4.12.10.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.9 - July 17, 2026

There is nothing new in version 4.12.9.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.8 - July 17, 2026

There is nothing new in version 4.12.8.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.7 - July 17, 2026

There is nothing new in version 4.12.7.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.6 - July 17, 2026

There is nothing new in version 4.12.6.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.5 - July 10, 2026

There is nothing new in version 4.12.5.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.4 - July 8, 2026
    
<details>
<summary>Bug fixes</summary>

  **Automation API**

  * Automation API enforces strict enum casing, breaking API CRD updates after GKO 4.11 upgrade [#11606](https://github.com/gravitee-io/issues/issues/11606)

  **GKO**

  * Comply to Automation API no spaces or dot in plan and page key policy, breaking API CRD updates after GKO 4.11 upgrade [#11606](https://github.com/gravitee-io/issues/issues/11606)

</details>


## Gravitee Kubernetes Operator 4.12.3 - July 7, 2026

There is nothing new in version 4.12.3.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.2 - July 2, 2026

There is nothing new in version 4.12.2.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.12.1 - July 2, 2026

There is nothing new in version 4.12.1.

> This version was generated to keep the kubernetes operator in sync with other gravitee products.
