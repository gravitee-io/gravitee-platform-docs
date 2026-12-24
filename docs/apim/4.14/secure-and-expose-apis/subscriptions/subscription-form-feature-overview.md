---
description: The subscription form lets an API Management 4.14 publisher collect details when a consumer subscribes. Learn what the feature offers.
---

# Subscription form feature overview

## Overview

The subscription form feature enables API publishers to define custom forms that API consumers complete when subscribing to API plans. Forms are authored in Gravitee Markdown (GMD) and collect structured metadata stored with each subscription. An environment can hold several forms, and each form applies to the APIs you assign to it. This feature replaces the legacy comment field from the Classic Portal.

## Key concepts

### Gravitee Markdown (GMD) content

GMD is a structured markup language used to define form fields and layout. Form content is authored in the Management Console using a form editor with live preview.

#### Supported form components

GMD supports the following form components:

<table>
    <thead>
        <tr>
            <th width="180">Component</th>
            <th width="320">Description</th>
            <th>Supported attributes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>gmd-input</code></td>
            <td>Single-line text input field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>placeholder</code>, <code>value</code>, <code>required</code>, <code>minLength</code>, <code>maxLength</code>, <code>pattern</code>, <code>readonly</code>, <code>disabled</code></td>
        </tr>
        <tr>
            <td><code>gmd-textarea</code></td>
            <td>Multi-line text input field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>placeholder</code>, <code>value</code>, <code>required</code>, <code>minLength</code>, <code>maxLength</code>, <code>rows</code>, <code>readonly</code>, <code>disabled</code></td>
        </tr>
        <tr>
            <td><code>gmd-select</code></td>
            <td>Dropdown selection field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>options</code>, <code>disabled</code></td>
        </tr>
        <tr>
            <td><code>gmd-checkbox</code></td>
            <td>Checkbox field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>readonly</code>, <code>disabled</code></td>
        </tr>
        <tr>
            <td><code>gmd-radio</code></td>
            <td>Radio button selection field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>options</code>, <code>readonly</code>, <code>disabled</code></td>
        </tr>
        <tr>
            <td><code>gmd-checkbox-group</code></td>
            <td>Multi-select checkbox group field. Subscribers select one or more options from a predefined or dynamically resolved list. Selected values are serialized as an alphabetically sorted, comma-separated string.</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>options</code>, <code>disabled</code></td>
        </tr>
    </tbody>
</table>

{% hint style="info" %}
`minLength` and `maxLength` validation attributes are only available on `gmd-input` and `gmd-textarea` components. `gmd-select`, `gmd-checkbox`, `gmd-radio`, and `gmd-checkbox-group` don't support length validation.
{% endhint %}

#### Common attributes

All components share these base attributes:

- **`fieldKey`** — Unique identifier for the form field. Used as the metadata key when the subscription is created.
- **`name`** — Name of the form field.
- **`label`** — Display label shown to the API consumer.
- **`value`** — Default value for the field.
- **`required`** — When set, the field is mandatory and the form can't be submitted without a value.
- **`disabled`** — Prevents the consumer from interacting with the field.

#### Validation

`gmd-input` and `gmd-textarea` support the following validation attributes:

- **`minLength`** — Minimum number of characters required.
- **`maxLength`** — Maximum number of characters allowed.
- **`pattern`** — (`gmd-input` only) Regular expression pattern the value is validated against.

Validation errors use the following error codes: `required`, `minLength`, `maxLength`, and `pattern`.

#### Dynamic options with EL expressions

Options on `gmd-select`, `gmd-radio`, and `gmd-checkbox-group` can be populated at runtime using Expression Language (EL) expressions that reference API or environment metadata. Expressions use the syntax `{#expression}:fallback1,fallback2`, where the fallback list after the `}:` separator is required.

For example, `options="{#api.metadata['features']}:Authentication,Rate Limiting"` renders the options resolved from the API's `features` metadata entry, and falls back to `Authentication,Rate Limiting` when that metadata entry doesn't exist.

The fallback list is applied when:

- The Developer Portal is rendering the form but the EL expression's metadata key doesn't exist on the API.
- The form is previewed in the Console subscription form editor, which doesn't resolve EL expressions against API metadata.

Invalid EL syntax produces configuration errors that block saving:

- Expressions that start with `#{`, or with `{` without a following `#`, report an `invalidElSyntax` error.
- Expressions without a fallback list after the `}:` separator report a `missingElFallback` error.

Starting with APIM 4.14.18, an `options` attribute that contains `]>` or `-->` is removed when the form is rendered, and the field has no options. Write `] >` in the expression instead.

### Backend validation

When an API consumer submits a subscription form, Gravitee validates every field on the backend before creating the subscription — not only in the browser. Invalid submissions are rejected with field-level error messages, so form constraints can't be bypassed by a misbehaving client. The same frontend error codes (`required`, `minLength`, `maxLength`, `pattern`) apply, and the backend additionally rejects `gmd-select`, `gmd-radio`, and `gmd-checkbox-group` submissions when the value isn't in the allowed options list.

### Subscription metadata

When an API consumer submits a subscription form, the form field values are stored as key-value pairs in the subscription's `metadata` property. Empty values (null, empty strings, whitespace-only) are filtered before storage.

{% hint style="info" %}
Metadata belongs to the subscription, not to the form itself. Each subscription stores its own metadata based on the form field values submitted at subscription time.
{% endhint %}

### Forms and APIs

An environment holds a list of subscription forms, each with a name that's unique in the environment. You assign each form to the APIs it applies to, and an API belongs to one form at most. The Developer Portal shows an API's form when a consumer subscribes to that API, provided the form is visible. An API with no assigned form, or whose form is hidden, has no subscription form.

The **Visible** toggle of each form in the Console controls whether consumers see it. A new form is hidden. When a form is hidden, it remains available through the Management API, and the Portal API returns 404 for the APIs assigned to it.

Subscription forms aren't displayed for Keyless plans or for API Product plans.

For the procedures, see [Creating and managing subscription forms](creating-and-managing-subscription-forms.md).

## Prerequisites

- The New Developer Portal is enabled for the environment.
- Your role in the Environment scope has the `METADATA` permission with the rights you need: **Read** to view subscription forms, **Create** to add one, **Update** to edit, assign APIs to, show, or hide one, and **Delete** to delete one. **Create** and **Delete** are needed from 4.13, so a custom role might need them added.
