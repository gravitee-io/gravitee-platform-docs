---
description: Review the security settings of the Gravitee Kubernetes Operator 4.13 before you run it in production or on a shared cluster.
---

# Security considerations

GKO's defaults are meant to get you started quickly. Before you run it in production, or on a cluster you share with other teams, take some time to review how it's set up.

This guide covers the main areas to look at, with the 4.13 release you need for each:

* [ ] [Install scope](security-considerations.md#install-scope): choose which namespaces GKO works on (any version)
* [ ] [RBAC](security-considerations.md#rbac): choose who can create contexts and Applications (any version)
* [ ] [Secret references](security-considerations.md#secret-references): keep them in the resource's namespace (4.13.24)
* [ ] [Template strings](security-considerations.md#template-strings): replace them with secret providers (any version)
* [ ] [HTTP client](security-considerations.md#http-client): cap the size of responses (4.13.24)
* [ ] [Webhooks](security-considerations.md#webhooks): restrict who can call them (4.13.14)
* [ ] [Gateway API](security-considerations.md#gateway-api): limit what each Gateway can access (4.13.24)

## Install scope

By default, GKO works on every namespace in the cluster. That suits a platform team running one operator for everyone. The next sections help you control what each team can do with it.

For cluster-scoped installations, we recommend defining an explicit list of the namespaces the operator can access:

```yaml
manager:
  scope:
    cluster: true
    namespaces: [platform, team-a, team-b]
```

You can also run one operator per namespace, by setting `manager.scope.cluster` to `false`. Teams are fully separated, but there's more to maintain: every namespace has its own release and its own ManagementContext. [Cluster vs Namespaced Install](../getting-started/installation/cluster-vs-namespaced-install.md) explains how to set it up.

If you use the Gateway API controller, keep the default scope. It needs access to the whole cluster.

For the roles the chart creates in each case, see [RBAC Customization](../getting-started/installation/rbac-customization.md).

## RBAC

ManagementContext, AMContext and Application resources are designed to reference credentials through Secrets. We recommend keeping write access to these kinds with the platform administrators. API authors only need to reference them.

This Role lets a team manage its APIs, and nothing more:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: api-author
  namespace: team-a
rules:
  - apiGroups: ["gravitee.io"]
    resources: [apiv4definitions, apiresources, sharedpolicygroups]
    verbs: [get, list, watch, create, update, patch, delete]
```

## Secret references

On a cluster-scoped installation, a ManagementContext in the `team-a` namespace can point to a Secret in the `team-b` namespace. You can prevent this by setting this Helm value:

```yaml
manager:
  crossNamespaceRefs:
    secrets: deny
```

A ManagementContext, an AMContext or an Application can then only point to Secrets in its own namespace. If it names another one and the [webhooks](security-considerations.md#webhooks) are on, `kubectl apply` fails:

```
Secret [team-b/apim-creds] is not in namespace [team-a]: cross-namespace Secret refs are denied
```

Without the webhooks, the resource is created with `ResolvedRefs=False` in its status. Resources that already exist get the same status the next time they reconcile. When that happens to a ManagementContext or an AMContext, the APIs and other resources that use it stop syncing too, until you fix the reference. If you delete one of them in the meantime, it stays in `Terminating` and goes away once the reference is fixed.

Find the resources to change before you switch:

```bash
kubectl get managementcontexts,amcontexts,applications.gravitee.io -A -o json | jq -r '
  .items[] | .metadata.namespace as $ns
  | select([.spec.auth.secretRef, .spec.cloud.secretRef, .spec.settings.tls.clientCertificates[]?.ref]
           | any(.namespace != null and .namespace != $ns))
  | "\(.kind) \($ns)/\(.metadata.name)"'
```

For each result, copy the Secret or ConfigMap next to the resource and remove `namespace` from the reference.

`secrets` covers `auth.secretRef` and `cloud.secretRef` on a ManagementContext, `auth.secretRef` on an AMContext, and client certificate `ref`s to a Secret on an Application.

An Application can also read its client certificates from a ConfigMap. ConfigMaps have their own value:

```yaml
manager:
  crossNamespaceRefs:
    configmaps: deny
```

The command above lists references to both. Templates always read from the resource's own namespace, whatever you set here.

## Template strings

When you write `[[ secret ]]` in a resource, the operator replaces it with the value and sends the result to APIM or AM. The secret ends up there in clear. We recommend using the APIM or AM Gateway's Kubernetes secret provider instead, because APIM or AM then only stores a reference to the Secret, and the gateway reads the value from the cluster.

To set it up, see [API secrets](https://documentation.gravitee.io/apim/4.13/prepare-a-production-environment/sensitive-data-management/api-secrets) in the APIM documentation, or [Domain secrets](https://documentation.gravitee.io/am/getting-started/configuration/domain-secrets) in the AM documentation.

Once your last template is gone, turn templating off:

```yaml
manager:
  templating:
    enabled: false
```

If you keep some templates, stick to `[[ secret "name/key" ]]`, `[[ configmap "name/key" ]]` and quoted strings. From 4.13.24, a resource that uses any other template syntax reports `Accepted=False`, and its changes don't reach APIM or AM until you rewrite it. The API itself keeps running.

## HTTP client

The operator stops reading an APIM or AM response after 64 MiB and fails the call. If you run the manager with less memory than the default 256Mi, lower the cap too:

```yaml
manager:
  httpClient:
    maxResponseBytes: 16777216 # 16 MiB
```

Leave enough room for your largest API definition. Setting `0` brings back the 64 MiB default.

## Webhooks

The webhooks are a nice addition if you want to catch errors early: a bad reference fails as soon as you apply the resource. They're optional. If you turn them off with `manager.webhook.enabled: false`, the operator still checks references, and you see the errors in the resource's status. [Admission validation](../overview/admission-validation.md) describes the checks.

The operator hides Secret values in webhook replies, and a Helm install serves the webhooks under a random path. You don't have to configure either, but the path is stored in the `gko-webhook-cert` Secret with the TLS key. Don't let anyone but the operator read it.

If you manage your own Kubernetes control plane, you can go further and only accept calls from the Kubernetes API server:

```yaml
manager:
  webhook:
    clientAuth:
      caSecret: gko-webhook-client-ca # holds the CA under ca.crt
      commonNames: [kube-apiserver-webhook-client]
```

{% hint style="warning" %}
Configure the API server first. Until it presents a certificate signed by this CA, every create, update and delete of a Gravitee resource is rejected.
{% endhint %}

The Kubernetes documentation explains [how to give the API server a certificate](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#authenticate-apiservers). If you change the CA later, restart the operator, because it only reads it when it starts.

## Gateway API

The [Gateway API controller](gateway-api/README.md) is experimental and off by default. If you don't use it, leave `gatewayAPI.controller.enabled` at `false` and skip this section.

In this section, a gateway is one that GKO deploys from a Kubernetes `Gateway` resource, not an APIM Gateway that you install yourself.

### Technical API

Each gateway has a technical API on port 18082. GKO generates its password and stores it in a Secret named `<gateway>-technical-api`. The health probes use the same password, so it also appears in the gateway's Deployment. Limit who can read both.

To change the password, update the Secret. GKO will roll the gateway pods when the Secret changes:

```bash
kubectl -n gateways patch secret my-gateway-technical-api \
  -p "{\"stringData\":{\"password\":\"$(openssl rand -hex 24)\"}}"
```

To manage the password yourself, set `gravitee_services_core_http_authentication_users_admin` in the gateway container's `env`, in the pod template of your `GatewayClassParameters`. You then have to set the header on the Gateway deployment probes too.

### ServiceAccount permissions

Each gateway runs with its own ServiceAccount. By default, the only Secrets it can read are the ones that hold the certificates of the gateway's TLS listeners.

You can add your own gateway settings in `GatewayClassParameters`, and a setting can get its value from another Secret. Here, the password of an outbound proxy comes from a Secret named `proxy-creds`:

```yaml
apiVersion: gravitee.io/v1alpha1
kind: GatewayClassParameters
metadata:
  name: my-gateway-params
spec:
  gravitee:
    yaml:
      system:
        proxy:
          type: HTTP
          host: proxy.example.com
          port: 3128
          username: gateway
          password: secret://kubernetes/proxy-creds:password
```

The gateway has to read that Secret, so its ServiceAccount needs permission to do it. First, create a Role that allows reading `proxy-creds`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: my-gateway-extra-secrets
  namespace: gateways
rules:
  - apiGroups: [""]
    resources: [secrets]
    resourceNames: [proxy-creds]
    verbs: [get, list, watch]
```

Then bind this Role to the gateway's ServiceAccount, which has the same name as the Gateway.

Gateways can still read ConfigMaps in every namespace, because that's how they load the APIs that GKO builds from your routes. Don't put secrets in ConfigMaps.

If you deleted Gateways before upgrading to 4.13.24, their ClusterRoles and ClusterRoleBindings may still be there. List them, then delete the ones whose Gateway is gone:

```bash
kubectl get clusterroles,clusterrolebindings -o json \
  | jq -r '.items[] | select(.metadata.ownerReferences[]?.kind=="Gateway") | "\(.kind)/\(.metadata.name)"'
```

### Client certificate

If your backends require a client certificate, store it in the Gateway's namespace:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
  namespace: gateways
spec:
  tls:
    backend:
      clientCertificateRef:
        name: backend-client
```

GKO mounts it in the gateway pod. If the reference names another namespace, the Gateway reports `ResolvedRefs=False`. Restart the gateway pods after you renew the certificate.

### Cross-namespace routes

A listener only accepts routes from the Gateway's own namespace by default. To open it to other teams, select their namespaces by label rather than using `from: All`:

```yaml
allowedRoutes:
  namespaces:
    from: Selector
    selector:
      matchLabels:
        gateway-access: allowed
```

This applies to HTTPRoutes and [KafkaRoutes](../overview/custom-resource-definitions/kafkaroute.md).

A route that sends traffic to a Service in another namespace also needs that namespace's permission, in the form of a ReferenceGrant. This one lets KafkaRoutes in `team-a` use Services in `kafka`:

```yaml
apiVersion: gateway.networking.k8s.io/v1beta1
kind: ReferenceGrant
metadata:
  name: team-a-kafka-routes
  namespace: kafka
spec:
  from:
    - group: gravitee.io
      kind: KafkaRoute
      namespace: team-a
  to:
    - group: ""
      kind: Service
```

For HTTPRoutes, use the group `gateway.networking.k8s.io` and the kind `HTTPRoute`. Without a grant, the route reports `RefNotPermitted`.

## Future releases

We plan to make some of these defaults stricter in a future major release. Reviewing them now means less to change then.
