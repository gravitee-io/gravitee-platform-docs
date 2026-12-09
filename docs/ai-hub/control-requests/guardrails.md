---
hidden: true
noIndex: true
description: Check every prompt or model answer in AI Hub for personal data, secrets, or anything else you define, and block the request or redact what matches.
---

# Manage guardrails

A guardrail checks the requests that your apps send to models, or the answers that come back, before they move on. It runs a list of checks in order. A check lets the call continue, replaces sensitive text with `[REDACTED]`, or blocks the call.

<figure><img src="../.gitbook/assets/guardrails.png" alt="Guardrails page listing one deployed guardrail that blocks calls and the number of calls it blocked."><figcaption>A guardrail that blocks calls shows how many it blocked.</figcaption></figure>

## Overview

* **Outcome.** A deployed guardrail that checks prompts or model answers, and blocks or redacts what matches.
* **Use this when.** You need to keep personal data, secrets, or other content out of your calls.
* **Not covered here.** For related tasks, see [Manage system models](../add-models/system-models.md "mention") and [Review decisions](../observe/decisions.md "mention").

## How guardrails work

The following points describe how guardrails work:

* A guardrail runs on **Prompt** (before AI Hub sends the request to the model) or **Model answer** (before AI Hub returns the answer). You can't change this later. To check both, create two guardrails.
* The checks run in the order that they are listed. The first check that blocks the call stops it.
* A guardrail applies to every call, or only to the calls from certain users, agents, teams, or access groups, or for certain models.
* Nothing runs until you deploy the guardrail. A change applies to new calls after you deploy it. Calls already in progress finish with the version they started with.
* Guardrails apply to calls to models. They don't apply to tool calls.

## Types of checks

<figure><img src="../.gitbook/assets/guardrail-types.png" alt="Guardrails step with the five types of check that you can add."><figcaption>The five types of check.</figcaption></figure>

The following table lists the types of checks:

<table>
    <thead>
        <tr>
            <th width="220">Check</th>
            <th>What it does</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Pattern</strong></td>
            <td>Matches text with a regular expression, and blocks the call or redacts the match.</td>
        </tr>
        <tr>
            <td><strong>PII detection</strong></td>
            <td>Finds personal data and secrets with built-in filters, and blocks the call or redacts what it finds. It needs no model.</td>
        </tr>
        <tr>
            <td><strong>PII redaction</strong></td>
            <td>Asks a token classifier to find personal data, and redacts it.</td>
        </tr>
        <tr>
            <td><strong>Decision</strong></td>
            <td>Asks a decision model a yes or no question about the call, or to place it on levels that you name. A yes blocks the call.</td>
        </tr>
        <tr>
            <td><strong>HTTP evaluator</strong></td>
            <td>Sends the text to an external service, which blocks the call or lets it through.</td>
        </tr>
    </tbody>
</table>

PII redaction and Decision need a [system model](../add-models/system-models.md "mention").

{% hint style="warning" %}
PII redaction, Decision, and HTTP evaluator send the content of the call to a system model or an external service. Choose a provider that you trust with that content.
{% endhint %}

## Create a guardrail

This example blocks requests that contain a card number. To create the guardrail, complete the following steps:

1. [Name the guardrail](#name-the-guardrail)
2. [Add a pattern check](#add-a-pattern-check)
3. [Set the activation and create the guardrail](#set-the-activation-and-create-the-guardrail)

### Name the guardrail

Complete the following steps:

1. Click **Guardrails**.
2. Click **Create guardrail**.
3. In the **Name** field, enter a name, such as `Block card numbers`.
4. Select **Prompt**.
5. Click **Next: guardrails**.

### Add a pattern check

Complete the following steps:

1. Click **Add a pattern**.

    <figure><img src="../.gitbook/assets/guardrail-pattern.png" alt="Add a pattern panel with the name, pattern, match mode, flags, and block or redact choice."><figcaption></figcaption></figure>

2. In the **Guardrail name** field, enter a name, such as `Card number`.
3. In the **Pattern** field, enter `\b(?:\d[ -]?){13,16}\b`. Use RE2 syntax, without slashes around it.
4. Under **On match**, select **Block**.
5. Click **Add guardrail**.

The pattern in this example also matches other long numbers.

### Set the activation and create the guardrail

Complete the following steps:

1. Click **Next: activation**.
2. Select **Always on**.
3. Click **Next: review**.
4. Click **Create guardrail**.

## Deploy a guardrail

1. Open the guardrail.
2. Click **Review and deploy**.
3. Optional: In the **Deployment label** field, enter a note, such as `First version`.
4. Click **Deploy revision**, followed by its number.

## Choose which calls it applies to

On the guardrail's **Activation** tab, choose one of the following options:

* **Off**. The guardrail runs on no call.
* **Always on**. The guardrail runs on every call to a model.
* **Only when a rule matches**. The guardrail runs when a call matches at least one rule. A rule has one or more conditions, and all of them need to be true.

A condition checks the user or agent, team, access group, identity provider, model, or virtual model. Save your change, and then deploy it.

## Turn off, roll back, or delete a guardrail

Choose one of the following actions:

* To stop a guardrail but keep its settings, open its **General** tab, click **Turn off**, and then confirm. AI Hub deploys the change.
* To go back to an earlier version, open the **Deployments** tab, open the menu of a revision, and then click **Roll back to this revision**.
* To delete a guardrail, turn it off first. Then open its menu, click **Delete**, type its name, and then click **Delete**. Its past decisions keep its name.

## Verification

To verify that the guardrail works, follow these steps:

1. Send a request that matches the guardrail. A blocked request returns a `400` status:

    ```json
    {"error":{"message":"Blocked by guardrail","type":"invalid_request_error","code":"guardrail_blocked"}}
    ```

2. Open the [Decisions](../observe/decisions.md "mention") page.
3. Check that the call appears as **Blocked**.

## If a guardrail doesn't work

Check the following causes:

* The guardrail isn't deployed. A draft runs on no call.
* The guardrail has no checks. Add at least one before you deploy it.
* The activation doesn't match the call. Check the rules on the **Activation** tab.
* A pattern isn't valid RE2 syntax. AI Hub reports the problem on the check after you save it.
* A call returns a `500` error with an HTTP evaluator. The evaluator failed, timed out, or gave an answer that neither blocks nor passes the call.

## Next steps

* [Review what guardrails did](../observe/decisions.md "mention")
* [Add a system model](../add-models/system-models.md "mention")
