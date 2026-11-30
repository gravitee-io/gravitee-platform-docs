# Guardrails

The following rule applies to new Guardrails:

- A Guardrail runs in one phase only.

## Manage Guardrail deployments

Undeploying a Guardrail changes which Guardrails your gateways run.

### Undeploy a Guardrail

When you undeploy a Guardrail, gateways stop running it.

If an LLM proxy runs a Guardrail that isn't deployed in the proxy's environment, the gateway rejects calls with `503 Service Unavailable` rather than letting them through unguarded.
