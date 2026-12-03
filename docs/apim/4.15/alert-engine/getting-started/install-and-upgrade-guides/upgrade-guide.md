---
description: Upgrading Alert Engine alongside API Management 4.14 changes only internals between the 1.6 and 2.0 lines. Learn what to check.
---

# Upgrade guide

## Upgrade to 3.1.0

AE 3.1.0 moves to Hazelcast 5.7, and its nodes can't join a cluster of older nodes. **Rolling updates are not supported by this version.**

If you run more than one node, stop all of them before you start the new ones. AE is unavailable for a few seconds, and the alert counters start over.

On Kubernetes, a rolling update gets stuck with the new pods in `CrashLoopBackOff`. Upgrade the Helm chart with the `Recreate` strategy instead. From a 3.0.x chart:

```bash
helm upgrade <release> graviteeio/ae --version 3.1.0 --reuse-values \
  --set engine.image.tag=3.1.0 \
  --set engine.deployment.strategy.type=Recreate \
  --set engine.deployment.strategy.rollingUpdate=null
```

The same command also fixes an upgrade that is already stuck.

From an older chart, `--reuse-values` fails because the 3.1.0 chart needs values that the old one doesn't have. Use your own values file instead:

```bash
helm upgrade <release> graviteeio/ae --version 3.1.0 -f <your-values.yaml> \
  --set engine.image.tag=3.1.0 \
  --set engine.deployment.strategy.type=Recreate \
  --set engine.deployment.strategy.rollingUpdate=null
```

`Recreate` then stays in the values of your release. To go back to rolling updates for the next upgrades, add this option to your next `helm upgrade`:

```bash
--set-json 'engine.deployment.strategy={"type":"RollingUpdate","rollingUpdate":{"maxUnavailable":1}}'
```

{% hint style="info" %}
With `engine.type: StatefulSet`, the strategy can't be changed and this command doesn't apply. Stop all the engine pods before you start the new ones.
{% endhint %}

## Upgrade to 2.0.0

Moving from 1.6.x to 2.0.0 should run smoothly, as only internals have changed.

Major changes:

* Rework of Alert Engine internals for better performance
* **Rolling updates are not supported by this version,** even if Hazelcast v5 (previously v4) ensures a rolling upgrade of its cluster nodes. **Blue/Green deployment** is recommended.

## Upgrade to 1.3.0

{% hint style="info" %}
**Please be aware**

AE v1.3.0 cannot run alongside a v1.2.x version. **Rolling updates are not supported by this version**.
{% endhint %}

Major changes:

* Upgrade to Hazelcast v4 (previously v3). Hazelcast V4 brings a lot of improvements and better stability when running on Kubernetes cluster.

## Deployment strategy

Since the upgrade to Hazelcast v4, AE v1.3.0 can no longer communicate with previous versions. Therefore it is not possible to upgrade AE using a rolling update strategy.

For version 1.3.0, we recommend opting for a **Blue/Green deployment** instead of a rolling update strategy, so you can switch all of your traffic when ready.

Be aware that you may lose some alerts during the upgrade, as all counters will be reset. This mostly depends on the duration of aggregated periods configured on the alerts (the longer the period, the more likely the loss of alerts is).

\
