---
hidden: false
noIndex: false
description: Reference for the Authorization Management policy editor, covering how to create, name, build, deploy, and delete a policy. Browse the full reference.
---

# Create, update, and delete policies

This is the comprehensive reference for the Authorization Management policy editor. Policies are written in Gravitee Authorization Policy Language (GAPL) and enforced by the gateway's Policy Decision Point (PDP).

## Policy editor overview

The policy editor opens as a slide-out panel from any policy management page: **MCPs**, **AI Models**, **APIs**, **A2A Agents**, or **Custom Policies**. It provides the following editing modes:

| Mode | Description |
|------|-------------|
| **Visual** | Build policies using statement cards with chip pickers for principals, actions, and resources. For an MCP policy, **Visual** is a tool-based view instead: the effect, one principal, the server's tools, which you can sort A–Z or group by intent, and an optional condition |
| **Classic** | MCP policies only. The statement cards that the other categories show under **Visual** |
| **Code** | Edit GAPL directly in a Monaco editor with syntax highlighting |

Toggle between modes in the editor header: **Visual / Code**, or **Visual / Classic / Code** for an MCP policy. When an MCP policy can't be shown in the tool-based view without losing detail, its **Visual** option is disabled with the explanation: "This policy can't be edited in the Visual editor without losing detail. Use Classic or Code." For the other categories, if your GAPL uses features the visual editor cannot represent, the **Visual** toggle is disabled with the explanation: "This policy uses GAPL the visual editor cannot represent."

## Create a policy

To create a policy, complete the following steps:

1. [Choose the policy category](#choose-the-policy-category)
2. [Open the editor](#open-the-editor)
3. [Name the policy](#name-the-policy)
4. [Build statements](#build-statements)
5. [Add conditions](#add-conditions)
6. [Set target gateways](#set-target-gateways)
7. [Save or deploy](#save-or-deploy)

### Choose the policy category

Navigate to the appropriate page under **Policy Management**. The following table lists each page, the policy type it creates, the target it applies to, and the resource groups available to it:

| Page | Policy type | Target | Resource groups |
|------|------------|--------|-----------------|
| **MCPs** | `MCP` | MCP Server | MCPServer, MCPTool, MCPPrompt, MCPResource |
| **AI Models** | `MODEL` | Model | LLMProvider, Model |
| **APIs** | `API` | API | API, Endpoint, DataField |
| **A2A Agents** | `AGENT` | Agent | Agent |
| **Custom Policies** | `CUSTOM` | None | User-defined |

### Open the editor

On the **AI Models**, **APIs**, or **A2A Agents** page, click **Create policy**. A **Create policy for** dialog opens so you can pick the catalog entry the policy applies to, and then the editor opens.

On the **MCPs** page, **Create policy** opens the **Create MCP policy** wizard, which builds one rule and applies it to one or more principals in four steps:

1. **MCP**. Choose the MCP server.
2. **Tools**. Choose **Permit** or **Forbid**, and select the tools of the server, sorted A–Z or grouped by intent, such as **READ** and **WRITE**. Optionally, click **Advanced condition** to add a condition.
3. **Principals**. Select one or more principals. Each principal gets its own policy. Optionally, under **Only when acting through**, restrict the policies to requests made through an agent identity.
4. **Review**. Name the policy, check what will be created, and optionally click **Show GAPL preview**. Then click **Create policy** to save it as a draft, or **Create and Deploy policy**.

The wizard writes each tool as both the action and the resource, such as `action == Action::"weather.get_forecast"` and `resource == MCPTool::"weather.get_forecast"`. To build the statements yourself instead, click **Switch to manual editor**: the **Create policy for** dialog opens, and then the editor opens in the **Classic** view.

On the **Custom Policies** page, click **Create Custom Policy**. The editor opens straight away, because a custom policy has no target.

### Name the policy

Enter a **Policy name**. The name is required, and the status badge shows **Draft**. The **Description** field is optional.

### Build statements

Each policy contains one or more statements. Each statement is built from the following parts:

| Part | Visual editor | GAPL syntax |
|------|--------------|-------------|
| **Effect** | Toggle between `permit` and `forbid` | `permit (…)` or `forbid (…)` |
| **Principal** | Chip picker from the **Principals** tab of the **Entities** page | `principal == User::"alice"` |
| **Action** | Chip picker from the **Actions** page | `action == Action::"GET"` |
| **Resource** | Chip picker scoped by resource group | `resource == API::"orders"` |
| **Agents** | Chip picker of imported agent identities | `context.agent == AgentIdentity::"planner"` |
| **Condition** | Condition block with snippet insertion | `when { context.time.hour >= 9 }` |

The **Agents** picker does not add a clause of its own. It writes a `context.agent` expression into the **Condition** field and joins it to any text already there with `&&`, so the agent restriction and your own condition are emitted together in a single `when { }` block.

#### Match modes

Each clause supports the following two match modes:

| Mode | Operator | Use case |
|------|----------|----------|
| **Exact** | `==` | Match this specific entity |
| **Includes** | `in` | Match this entity and its descendants |

For principal clauses, the default depends on the following entity types:

* **Groups and Roles** default to **Includes**. They are membership containers.
* **Users**, **Service Accounts**, and **Agent Identities** default to **Exact**. They are leaf principals.

#### Multiple entities in a clause

A GAPL principal or resource scope binds a single entity, so the **Principal** and **Resource** pickers each hold one entity and a new selection replaces the current one. The **Action** and **Agents** pickers accept several entities. When a clause holds multiple entities, GAPL joins them with `in [list]`:

```
permit (
  principal == User::"alice",
  action in [Action::"GET", Action::"POST"],
  resource == API::"orders"
);
```

### Add conditions

On a statement card, expand the **Condition** section, which is marked **Optional**. The editor shows pre-built condition snippets specific to the policy category, each one a chip prefixed with a plus sign. You can also type custom conditions.

### Set target gateways

The **Target gateways** picker scopes the policy to specific PDP gateways. Select **\* (every registered PDP)** to cover every PDP, or pick individual targets from registered PDP gateways. Left empty, the policy runs only in the default engine of every gateway, not in a named PDP.

### Save or deploy

The following table lists each save and deploy action, the status it produces, and the toast message it shows:

| Action | Status after | Toast message |
|--------|-------------|---------------|
| **Create policy** | `DRAFT` | — |
| **Create and Deploy policy** | `DEPLOYED` | "Policy created and deployed. Gateway sync expected within 30s." |
| **Update policy** | Unchanged | — |
| **Deploy to PDP Runtime** | `DEPLOYED` | "Policy deployed. Gateway sync expected within 30s." |
| **Undeploy** | `DISABLED` | "Policy undeployed. Gateway sync will drop it within 30s." |

#### Confirm an open policy

A statement is open when it leaves its principal or its resource unconstrained, for example `permit (principal, action, resource);`. While a policy has an open statement, the editor shows a **This policy is open** banner. Saving or deploying the policy first opens a dialog of the same name, which says how the policy is open:

* "A statement permits any principal on every resource." (or "forbids every principal")
* "A statement permits any principal." (or "forbids every principal")
* "A statement applies to every resource."
* "Part of this policy could not be checked for an open principal or resource.", when the editor can't read part of the policy

Select **Keep editing** to go back to the editor, or select the action again to continue. Deploying an open policy from the list with **Deploy to PDP** asks the same way.

#### Fix schema problems before you deploy

A PDP gateway is strict when its strict mode is on. See [Strict mode](../evaluate/configure-gravitee-gateway-as-runtime.md#strict-mode).

When a policy targets a strict PDP gateway, the editor checks the policy against the schema of that gateway shortly after you stop typing. Problems appear in the **Problems** strip. The strip shows the number of problems and the affected PDP gateways. Each problem has the following parts:

* A plain-language headline.
* A sentence that explains how to fix it, with links to the schema documents.
* The message from the engine.

A policy that doesn't parse, or that targets a PDP gateway that doesn't exist, is listed first.

To fix the problems, complete the following steps:

1. Fix each problem in the policy text, or click a schema document link to fix the schema. The link opens the schema document in a new tab, so your unsaved text is kept. The schema document shows a banner that lists the problems. The editor checks the policy again when you return to its tab.
2. Optional: Click **Check again** to recheck the policy.
3. Click **Create and Deploy policy** or **Deploy to PDP Runtime**.

While problems remain, the following apply:

* Both deploy buttons are disabled, and the reason appears with them.
* You can still save the policy as a draft with **Save draft**.
* For a deployed policy, **Update policy** is disabled, because saving a deployed policy deploys the new text.

The **Problems** strip disappears once the policy matches the schema, and the deploy buttons are enabled.

The server can still refuse **Create and Deploy policy** after the editor allowed it, for example when the schema changed after the editor's check. The policy is then kept as a draft and the editor reopens on it. Retrying saves that draft instead of creating a second one.

If you can't read the schema, you don't get the live check. Problems appear only after the server refuses the save. If the live check fails for another reason, the **Problems** strip doesn't show problems and the server decides whether the deploy succeeds.

## Update a policy

1. On the policy list page, click a policy name to open the editor.
2. Modify statements, conditions, or metadata.
3. Click **Update policy** to save your changes.
4. If the policy is deployed, changes take effect after gateway sync, which takes about 30 seconds.

## Policy lifecycle states

The following table lists each policy status, what it means, and the transitions available from it:

| Status | Meaning | Transitions |
|--------|---------|-------------|
| **Draft** | Saved, not enforced | Deployed |
| **Deployed** | Active, enforced by the gateway | Disabled, by clicking **Undeploy** |
| **Disabled** | Suspended, not enforced | Deployed, by clicking **Deploy to PDP Runtime** |

{% hint style="info" %}
A `DEPLOYED` policy never returns to `DRAFT`. Undeploy writes `DISABLED` instead. To return to a draft-like state, undeploy the policy, and then edit it.
{% endhint %}

## Deploy, undeploy, or clone a policy from the list

The menu at the end of each row of a policy list offers **Edit**, **Deploy to PDP** or **Undeploy**, **Clone**, and **Delete**, depending on your permissions:

* **Deploy to PDP** deploys a draft or disabled policy, and **Undeploy** disables a deployed one.
* **Clone** saves a copy of the policy as a draft, named like the policy with `(copy)` at the end. The copy keeps the GAPL, the description, and the target gateways of the policy, and isn't enforced until you deploy it. To clone the policy again, rename the first copy.

To test a policy before you deploy it, see [Simulate policy decisions](../test/simulate-policy-decisions.md).

## Delete a policy

On the policy list page, delete a policy using the row-level action menu. When you delete a deployed policy, the gateway drops it from enforcement on the next sync cycle.

## Round-trip between the Visual and Code views

The following table describes what happens when you switch between the **Visual** and **Code** views:

| Scenario | Behavior |
|----------|----------|
| Visual to Code | The generated GAPL is populated in the Monaco editor |
| Code to Visual | The parser attempts to convert GAPL back to statement cards. If the GAPL uses unsupported features, the **Visual** toggle is disabled |
| Code edits while drafting | While drafting a new policy, the code editor mirrors the generated GAPL until you edit directly |

## GAPL template

A new policy starts with a single empty `permit` statement. The **Code** view renders it as the following GAPL, with the policy name as a comment:

```
// Policy: <policy name>
// Target: <target name>

permit (
  principal,
  action,
  resource
);
```

The `// Target:` comment is only present for the categories that have a target, which are **MCPs**, **AI Models**, **APIs**, and **A2A Agents**. A custom policy has no target, so its template opens with the `// Policy:` comment alone.

## Permissions

The following table lists the permission each policy action requires:

| Action | Required permission |
|--------|-------------------|
| Create policy | `ENVIRONMENT_AUTHZ_POLICIES[CREATE]` |
| Update policy | `ENVIRONMENT_AUTHZ_POLICIES[UPDATE]` |
| Deploy or undeploy | `ENVIRONMENT_AUTHZ_PDP[UPDATE]` |
| Delete policy | `ENVIRONMENT_AUTHZ_POLICIES[DELETE]` |
| Check a policy against the schema while you edit it | `ENVIRONMENT_AUTHZ_SCHEMA[READ]` |

## Audit trail

Gravitee records the changes you make to a policy in the audit trail of the environment. To read it, see [Review organization and environment audit logs](../../platform-management/review-audit-logs.md). The **Target** of an event holds the ID of the policy. An event carries the policy before and after the change, with its text and the PDP gateways it targets. The event type and type filters of the **Audit** page don't offer these events, so narrow the trail with the time filter instead.

| Change | Event |
|--------|-------|
| Create a policy, or clone one | `POLICY_CREATED` |
| Save changes to a policy | `POLICY_UPDATED` |
| Deploy a policy | `POLICY_DEPLOYED` |
| Undeploy a policy | `POLICY_DISABLED` |
| Delete a policy | `POLICY_DELETED` |

Deploying or undeploying a policy from the editor saves it first, so two events are recorded: `POLICY_UPDATED`, then `POLICY_DEPLOYED` or `POLICY_DISABLED`. **Create and Deploy policy** records `POLICY_CREATED`, then `POLICY_DEPLOYED`. Deploying or undeploying from the list records the deploy or undeploy event alone.

## Next steps

* [MCP policy examples](mcp-policy-examples.md). Real-world MCP policy patterns.
* [API policy examples](api-policy-examples.md). API access control patterns.
* [AI policy example](ai-policy-example.md). Model access and guardrail policies.
* [Custom policies overview](custom-policies/custom-policies-overview.md). Policies for non-routed resources.
