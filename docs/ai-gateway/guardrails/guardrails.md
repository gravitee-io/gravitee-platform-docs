---
hidden: true
noIndex: true
description: Check every prompt or model answer in AI Gateway for personal data, secrets, or anything else you define, and block the request or redact what matches.
---

# Manage guardrails

A guardrail checks the requests that your apps send to models, or the answers that come back, before they move on. It runs a list of checks in order. A check lets the call continue, replaces sensitive text with `[REDACTED]`, or blocks the call.

<figure><img src="../.gitbook/assets/guardrails.png" alt="Guardrails page listing one deployed guardrail that blocks calls and the number of calls it blocked."><figcaption>A guardrail that blocks calls shows how many it blocked.</figcaption></figure>

## Overview

Use this page when you need to keep personal data, secrets, or other content out of your calls. A guardrail checks prompts or model answers, and blocks or redacts what matches. For the models that some checks use, see [Manage system models](../connect/system-models.md). To see what a guardrail did to a call, see [Review decisions](../observe/decisions.md).

## How guardrails work

The following points describe how guardrails work:

* A guardrail runs on **Prompt** (before AI Gateway sends the request to the model) or **Model answer** (before AI Gateway returns the answer). You can't change this later. To check both, create two guardrails.
* The checks run in the order that they are listed. The first check that blocks the call stops it.
* A guardrail applies to every call, or only to the calls from certain users, agents, teams, or access groups, or for certain models.
* Nothing runs until you deploy the guardrail. A change applies to new calls after you deploy it.
* A guardrail with no checks can't be deployed.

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
            <td><strong>Regex</strong></td>
            <td>Matches an RE2 pattern, such as a recognisable credential format, and blocks the call or redacts the match.</td>
        </tr>
        <tr>
            <td><strong>PII detection (patterns)</strong></td>
            <td>Applies packs of built-in filters, such as personal identifiers or secrets, and redacts what they find or blocks the call. It needs no model.</td>
        </tr>
        <tr>
            <td><strong>PII redaction</strong></td>
            <td>Replaces the personal data that a system model finds, and continues with the redacted text.</td>
        </tr>
        <tr>
            <td><strong>Generic decision</strong></td>
            <td>Asks a system model a question about the call: yes or no, or where the call sits on levels that you name.</td>
        </tr>
        <tr>
            <td><strong>HTTP evaluator</strong></td>
            <td>Sends the prompt or answer to an external HTTP service, whose answer blocks the call or lets it through.</td>
        </tr>
    </tbody>
</table>

PII redaction and Generic decision need a [system model](../connect/system-models.md).

{% hint style="warning" %}
PII redaction, Generic decision, and HTTP evaluator send the content of the call to a system model or an external service. Choose a provider that you trust with that content.
{% endhint %}

## Create a guardrail

This example blocks requests that contain a card number. To create the guardrail, complete the following steps:

1. [Name the guardrail](#name-the-guardrail)
2. [Add a pattern check](#add-a-pattern-check)
3. [Set the activation and create the guardrail](#set-the-activation-and-create-the-guardrail)

### Name the guardrail

Complete the following steps:

1. Click **Controls**.
2. Click **Guardrails**.
3. Click **Create guardrail**.
4. In the **Name** field, enter a name, such as `Block card numbers`.
5. Optional: In the **Description (optional)** field, enter a description.
6. In the **Phase** section, select **Prompt**.
7. Click **Next: guardrails**.

### Add a pattern check

Complete the following steps:

1. Click **Add a pattern**.

    <figure><img src="../.gitbook/assets/guardrail-pattern.png" alt="Add a pattern panel with the name, pattern, match mode, flags, and block or redact choice."><figcaption></figcaption></figure>

2. In the **Guardrail name** field, enter a name, such as `Card number`.
3. In the **Pattern** field, enter `\b(?:\d[ -]?){13,16}\b`. Use RE2 syntax, without slashes around it. Patterns can't refer back to earlier matches.
4. Optional: In the **Match mode** field, select **Find a match anywhere** or **Match the entire text**. Optional: Select **Flags**, such as **Ignore case**.
5. In the **On match** section, select **Block**. The caller then gets an error instead of an answer. **Redact** replaces each match with `[REDACTED]` and continues.
6. Click **Add guardrail**.

The pattern in this example also matches other long numbers.

### Set the activation and create the guardrail

Complete the following steps:

1. Click **Next: activation**.
2. Select **Always on**.
3. Click **Next: review**.
4. Click **Create guardrail**.

## Deploy a guardrail

1. Open the guardrail.
2. In the banner that says the guardrail isn't deployed, click **Review and deploy**.
3. Optional: In the **Deployment label (optional)** field, enter a note, such as `First version`.
4. Click **Deploy revision**, followed by its number.

## Choose which calls it applies to

On the guardrail's **Activation** tab, choose one of the following options:

* **Off**. The guardrail runs on no call.
* **Always on**. The guardrail runs on every call to a model.
* **Only when a rule matches**. The guardrail runs when a call matches at least one rule. A rule has one or more conditions, and every one of them needs to be true.

A condition checks the user or agent, team, access group, identity provider, model, or virtual model. Each condition matches **is any of** or **is none of** the values that you pick. To add a rule, click **Add rule**. To add a condition, click **Add condition**. Save your change, and then deploy it.

## Turn off, roll back, or delete a guardrail

Choose one of the following actions:

* To stop a guardrail but keep its settings, open its **General** tab, click **Turn off**, and then click **Turn off** again. AI Gateway deploys the change.
* To go back to an earlier version, open the **Deployments** tab, open the menu of a revision, click **Roll back to this revision**, and then click **Roll back to revision** followed by its number. Changes that you haven't deployed are discarded.
* To delete a guardrail, open its menu in the list, or open its **General** tab, and then click **Delete**. A guardrail that is running needs to be turned off first. If the guardrail was ever deployed, type its name. Then confirm. Its past decisions keep its name.

## Verification

To verify that the guardrail works, follow these steps:

1. Send a request that matches the guardrail. A blocked request gets an error instead of an answer.
2. Click **Observability**.
3. Click **Decisions**. See [Decisions](../observe/decisions.md).
4. Check that the call appears as **Blocked**.

## If a guardrail doesn't work

Check the following causes:

* The guardrail isn't deployed. A draft runs on no call.
* The guardrail has no checks. Add at least one before you deploy it.
* The activation doesn't match the call. Check the rules on the **Activation** tab.
* A pattern isn't valid RE2 syntax. AI Gateway reports the problem on the check after you save it.
* A call fails with an HTTP evaluator, and its decision reads **Error**. The evaluator failed, timed out, or gave an answer that neither blocks nor passes the call.

## Next steps

Continue with one of the following tasks:

* [Review what guardrails did](../observe/decisions.md)
* [Add a system model](../connect/system-models.md)
