---
hidden: true
noIndex: true
description: Send AI Gateway requests to a different model based on who calls, which model they ask for, or what the message says, without changing your apps.
---

# Manage routing strategies

A routing strategy sends requests to a model other than the one your app asks for. You decide which requests it applies to and where they go. Your apps stay as they are.

If you only need a backup when a model fails, create a [virtual model](../connect/virtual-models.md) instead.

<figure><img src="../.gitbook/assets/routing-strategies.png" alt="Routing strategies page with one enforcing strategy that sends every call to a virtual model."><figcaption>One strategy sends every call to a virtual model.</figcaption></figure>

## Overview

Use this page when you want to route requests by who calls, which model they ask for, or what the message says. A strategy sends matching requests to a different model, and your apps keep asking for the model they already use. For a simple backup when a model fails, see [Manage virtual models](../connect/virtual-models.md). For the models that routing by message content uses, see [Manage system models](../connect/system-models.md).

## How strategies work

The following points describe how strategies work:

* Strategies are read in the order that they are listed. The first enforcing strategy that is active for a request takes it.
* Requests that no enforcing strategy takes go to the model that they asked for.
* Routing never adds access. The caller needs access to the model that they ask for and to the model that the request is sent to.
* Routing applies to the `/chat/completions`, `/responses`, and `/messages` paths.
* A call that continues a turn goes back to the model that the turn went to.
* A strategy in **Observe** mode never moves a request, and later enforcing strategies can still route it.

## Create a strategy

To create a strategy, complete the following steps:

1. [Name the strategy and set when it is active](#name-the-strategy-and-set-when-it-is-active)
2. [Choose where requests go](#choose-where-requests-go)
3. [Review and create the strategy](#review-and-create-the-strategy)

### Name the strategy and set when it is active

Complete the following steps:

1. Click **Controls**.
2. Click **Routing strategies**.
3. Click **Create strategy**.
4. Enter a name.
5. Optional: Enter a description.
6. Click **Next: activation**.
7. Choose when the strategy is active:
   * **Always on**. The strategy applies to every request.
   * **Only when a rule matches**. The strategy applies to requests from certain users, agents, teams, or access groups, or for certain models. A condition uses the operator **is any of**, **is none of**, or **starts with**.
   * **Off**. The strategy applies to no request.

### Choose where requests go

Complete the following steps:

1. Click **Next: routing rules**.
2. Optional: Click **Add a rule**, and then choose **Match criteria** or **Map cases** to route by the content of the message. See [Routing rules](#routing-rules).
3. In the **If no rule matches** section, choose where the remaining requests go.

To send every request to one model, add no rules, and choose that model in **If no rule matches**.

### Review and create the strategy

Complete the following steps:

1. Click **Next: review**.
2. If other strategies take calls first, choose where the strategy goes in the order: **Above** followed by a strategy name, or **Last**. New strategies go last by default.
3. Select **Observe** or **Enforce**:
   * **Observe**. This mode records where requests would go, and who would be refused, without moving anything. It is recommended to start with.
   * **Enforce**. This mode sends requests where the rules say, from the next request.

    <figure><img src="../.gitbook/assets/routing-strategy-review.png" alt="Review step with the strategy summary and the Observe and Enforce choice."><figcaption></figcaption></figure>

4. Click **Create strategy**.

If some callers can't use the target model, the review step warns you. Give the model to their access group, or change the rule or the activation. In **Enforce** mode, AI Gateway also asks you to confirm: click **Create anyway**.

AI Gateway then opens the strategy's **Activation** page.

{% hint style="info" %}
* **`403` `Your access groups do not include the model this call is routed to`.** Give the caller access to the target model, or change the strategy.
* **`503` `No connection offers a model this call can be sent to`.** No provider connection offers the target model. Choose another target.
{% endhint %}

## Routing rules

Rules read the last user message, in order. The first rule that matches decides where the request goes. Each rule needs a [system model](../connect/system-models.md). The following table lists the criteria and the system model that each one uses:

<table>
    <thead>
        <tr>
            <th width="200">Criterion</th>
            <th width="220">System model</th>
            <th>What it checks</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Personal data</strong></td>
            <td>Token classifier</td>
            <td>Whether personal data is detected.</td>
        </tr>
        <tr>
            <td><strong>Intent</strong></td>
            <td>Decision model</td>
            <td>Which of the intents that you describe fits.</td>
        </tr>
        <tr>
            <td><strong>Complexity</strong></td>
            <td>Decision model</td>
            <td>Whether the message is easy, medium, or hard.</td>
        </tr>
        <tr>
            <td><strong>Task type</strong></td>
            <td>Decision model</td>
            <td>Which of the tasks that you name fits.</td>
        </tr>
        <tr>
            <td><strong>Question</strong></td>
            <td>Decision model</td>
            <td>Whether the answer to your yes or no question is yes.</td>
        </tr>
        <tr>
            <td><strong>Choice</strong></td>
            <td>Decision model</td>
            <td>Which of your answers to a question applies.</td>
        </tr>
    </tbody>
</table>

A rule that uses **Match criteria** routes to a model when its criteria match. A rule that uses **Map cases** routes each answer to its own model, and needs to be the last rule. Rules that route a message away stop later rules from reading it, so the order also decides which system model sees a message.

A yes or no **Question** matches at a probability of 0.5 or more. **Choice** needs a question and at least two answers.

If a system model fails or takes too long, the rule doesn't match, and the request continues.

{% hint style="info" %}
A rule that sends requests straight to a model has no failover. To keep failover, send them to a virtual model.
{% endhint %}

## Test a strategy

1. Click **Controls**.
2. Click **Routing strategies**.
3. Click **Test routing**. The button appears when at least one strategy exists.
4. In the **Who calls** field, choose who calls.
5. In the **They ask for** field, choose the model.
6. Choose their access groups. Without one, every call is refused.

The test shows where a call would go, with the strategies as saved. It lists which strategies see the call, where the call goes, and what observing strategies would record.

## Change the order or delete a strategy

Choose one of the following actions:

* To change the order, open a strategy's menu, and then click **Move up** or **Move down**. The first strategy has no **Move up**, and the last has no **Move down**.
* To delete a strategy, open its menu, click **Delete…**, and then click **Delete strategy**. If the deletion would refuse calls, the button reads **Delete anyway**. Its past decisions stay. You can't undo this.

## Verification

To verify that the strategy works, follow these steps:

1. Send a request that the strategy applies to.
2. Check that the `X-AIHub-Model` response header names the model that answered.
3. To see where a strategy sent each call, or would have sent it, open the strategy.
4. Click **Decisions**.

## Next steps

Continue with one of the following tasks:

* [Add a system model](../connect/system-models.md)
* [Review activity](../observe/activity.md)
