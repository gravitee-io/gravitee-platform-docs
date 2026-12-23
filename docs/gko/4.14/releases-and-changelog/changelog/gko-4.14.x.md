# GKO 4.14.x

## Gravitee Kubernetes Operator 4.14.15 - December 18, 2026

There is nothing new in versions 4.14.13, 4.14.14 and 4.14.15.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.14.12 - December 16, 2026

There is nothing new in versions 4.14.7, 4.14.8, 4.14.9, 4.14.10, 4.14.11 and 4.14.12.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.14.6 - December 16, 2026
    
<details>
<summary>Bug fixes</summary>

  **GKO**

  * PortalListing fails to find an API deployed before GKO 4.12 [#12168](https://github.com/gravitee-io/issues/issues/12168)

  **Others**

  * GKO admission slows with API count and OOMs on bulk apply [#12174](https://github.com/gravitee-io/issues/issues/12174)

</details>


## Gravitee Kubernetes Operator 4.14.5 - December 8, 2026

There is nothing new in versions 4.14.4 and 4.14.5.

> These versions were generated to keep the kubernetes operator in sync with other gravitee products.


## Gravitee Kubernetes Operator 4.14.3 - December 4, 2026

> Versions 4.14.1 and 4.14.2 ship the same changes. They were generated to keep the kubernetes operator in sync with other gravitee products.

    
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
