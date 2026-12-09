---
hidden: true
noIndex: true
description: Send AI Hub requests to a different model based on who calls, which model they ask for, or what the message says, without changing your apps.
---

# Routing strategies

A routing strategy sends requests to a model other than the one your app asks for. You decide which requests it applies to and where they go. Your apps stay as they are.

If you only need a backup when a model fails, create a [virtual model](../add-models/virtual-models.md) instead.

<figure><img src="../.gitbook/assets/routing-strategies.png" alt="Routing strategies page with one enforcing strategy that sends every call to a virtual model"><figcaption></figcaption></figure>

## How strategies work

* Strategies are read from top to bottom. The first enforcing strategy that is active for a request takes it.
* Requests that no enforcing strategy takes go to the model that they asked for.
* Routing never adds access. The caller needs access to the model that they ask for and to the model that the request is sent to.
* Routing applies to the `/chat/completions`, `/responses`, and `/messages` paths.

## Create a strategy

1. Click **Routing strategies**, and then click **Create strategy**.
2. Enter a name, and then click **Next: activation**.
3. Choose when the strategy is active:
   * **Always on**: every request.
   * **Only when a rule matches**: requests from certain users, agents, teams, or access groups, or for certain models.
   * **Off**: no request.
4. Click **Next: routing rules**.
5. Optional: Click **Add a rule** to route by the content of the message. See [Routing rules](#routing-rules).
6. Under **If no rule matches**, choose where the remaining requests go.
7. Click **Next: review**.
8. Select **Observe** or **Enforce**:
   * **Observe** records where requests would go, without moving them. Start here.
   * **Enforce** sends requests where the rules say.

   <figure><img src="../.gitbook/assets/routing-strategy-review.png" alt="Review step with the strategy summary and the Observe and Enforce choice"><figcaption></figcaption></figure>

9. Click **Create strategy**. If AI Hub warns that some requests would be refused, check the callers' access before you continue.

To send every request to one model, add no rules, and choose that model under **If no rule matches**.

## Routing rules

Rules read the last user message, in order. The first rule that matches decides where the request goes. Each rule needs a [system model](../add-models/system-models.md).

<table><thead><tr><th width="200">Criterion</th><th width="220">System model</th><th>What it checks</th></tr></thead><tbody><tr><td><strong>Personal data</strong></td><td>Token classifier</td><td>Whether personal data is detected.</td></tr><tr><td><strong>Intent</strong></td><td>Decision model</td><td>Which of the intents that you describe fits.</td></tr><tr><td><strong>Complexity</strong></td><td>Decision model</td><td>Whether the message is easy, medium, or hard.</td></tr><tr><td><strong>Task type</strong></td><td>Decision model</td><td>Which of the tasks that you name fits.</td></tr><tr><td><strong>Question</strong></td><td>Decision model</td><td>Whether the answer to your yes or no question is yes.</td></tr><tr><td><strong>Choice</strong></td><td>Decision model</td><td>Which of your answers to a question applies.</td></tr></tbody></table>

A rule that uses **Match criteria** routes to a model when its criteria match. A rule that uses **Map cases** routes each answer to its own model, and must be the last rule.

If a system model fails or takes too long, the rule doesn't match, and the request continues.

{% hint style="info" %}
A rule that sends requests straight to a model has no failover. To keep failover, send them to a virtual model.
{% endhint %}

## Test a strategy

1. Click **Routing strategies**, and then click **Test routing**.
2. Choose who calls and which model they ask for.

The test shows which strategies see the request and where it can go. It sends no message, so it lists every possible route instead of evaluating your rules.

## Verification

Send a request that the strategy applies to. The `X-AIHub-Model` response header names the model that answered. For a strategy in **Observe** mode, open the strategy, and then click **Decisions** to see where requests would go.

## Change the order or delete a strategy

* To change the order, open a strategy's menu, and then click **Move up** or **Move down**.
* To delete a strategy, open its menu, click **Delete**, and then confirm. Its past decisions stay.

## If a request is refused

<table><thead><tr><th width="360">Status and message</th><th>What to do</th></tr></thead><tbody><tr><td><code>403</code> <code>Your access groups do not include the model this call is routed to</code></td><td>Give the caller access to the target model, or change the strategy.</td></tr><tr><td><code>503</code> <code>AIHUB_TARGET_UNAVAILABLE</code></td><td>No provider connection offers the target model. Choose another target.</td></tr></tbody></table>

## Next steps

* [Add a system model](../add-models/system-models.md).
* [Review activity](../observe/activity.md).
