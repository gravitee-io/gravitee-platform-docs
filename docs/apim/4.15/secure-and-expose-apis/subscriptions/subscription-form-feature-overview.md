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
            <td>Dropdown selection field. With <code>multiple</code>, <code>searchable</code>, or <code>add-tag</code>, it becomes a combobox that accepts several values, filters the options as the consumer types, or accepts typed values.</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>options</code>, <code>disabled</code>, <code>multiple</code>, <code>searchable</code>, <code>add-tag</code>, <code>pattern</code></td>
        </tr>
        <tr>
            <td><code>gmd-checkbox</code></td>
            <td>Checkbox field</td>
            <td><code>fieldKey</code>, <code>name</code>, <code>label</code>, <code>value</code>, <code>required</code>, <code>readonly</code>, <code>disabled</code>, <code>false-value</code></td>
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
- **`pattern`** — (`gmd-input`, and `gmd-select` with `add-tag`) Regular expression pattern the value is validated against. The whole value must match. On `gmd-select`, only the browser checks it.

Validation errors use the following error codes: `required`, `minLength`, `maxLength`, and `pattern`.

#### Several values, search, and free values in `gmd-select`

`gmd-select` accepts three attributes that turn the dropdown into a combobox:

- **`multiple`** — The consumer can choose several values. The values are shown as tags and sent as one comma-separated string, sorted like `gmd-checkbox-group` values (for example, `"APAC,EMEA"`). The list offers **Select all**, which selects the options that match the search, and **Clear**.
- **`searchable`** — Typing filters the options, ignoring letter case, so a list of a few hundred values stays usable.
- **`add-tag`** — The consumer can type a value that isn't in the options, and then add it. A typed value that matches an option except for letter case selects that option. A value can't contain a comma, because the comma separates values.

These are HTML boolean attributes: the bare attribute (`multiple`) or `multiple="true"` turns the behavior on, and `multiple="false"` or no attribute leaves it off. `addTag` is accepted as well as `add-tag`.

With `add-tag`, `pattern` is a regular expression that the typed values must match. A value that doesn't match shows an error while it's typed and can't be added.

- The whole value must match, with or without `^` and `$`.
- With `multiple`, each value is checked on its own.
- The listed options are always accepted, even when they don't match.
- Without `add-tag`, `pattern` has no effect, because only the options are accepted.
- An invalid regular expression reports an `invalidRegex` configuration error.
- Inside the attribute, write `"` as `\x22`, and write `>` as `\x3e` when it follows `]` or `--`. Otherwise, the attribute is removed and the typed values aren't checked.

{% hint style="warning" %}
The `pattern` of a `gmd-select` helps the consumer fill in the form. It isn't a security control: only the browser checks it, so a subscription created by calling the API directly can hold a value that doesn't match.
{% endhint %}

```html
<gmd-select fieldKey="region" name="region" label="Regions" multiple searchable add-tag pattern="[A-Z]{4}"
  options="{#api.metadata['regions']}:EMEA,AMER,APAC"></gmd-select>
```

#### Unchecked checkbox

By default, an unchecked `gmd-checkbox` sends `"false"`, and a checked one sends `"true"`. Set `false-value=""` to send nothing when the box is unchecked, so that the field stays empty:

```html
<gmd-checkbox fieldKey="internal" name="internal" label="Internal use only" false-value=""></gmd-checkbox>
```

`falseValue` is accepted as well as `false-value`.

#### Dynamic options with EL expressions

Options on `gmd-select`, `gmd-radio`, and `gmd-checkbox-group` can be populated at runtime using Expression Language (EL) expressions that reference API or environment metadata. Expressions use the syntax `{#expression}:fallback1,fallback2`, where the fallback list after the `}:` separator is required.

For example, `options="{#api.metadata['features']}:Authentication,Rate Limiting"` renders the options resolved from the API's `features` metadata entry, and falls back to `Authentication,Rate Limiting` when that metadata entry doesn't exist.

The fallback list is applied when:

- The Developer Portal is rendering the form but the EL expression's metadata key doesn't exist on the API.
- The form is previewed in the Console subscription form editor, which doesn't resolve EL expressions against API metadata.

Invalid EL syntax produces configuration errors that block saving:

- Expressions that start with `#{`, or with `{` without a following `#`, report an `invalidElSyntax` error.
- Expressions without a fallback list after the `}:` separator report a `missingElFallback` error.

An `options` attribute that contains `]>` or `-->` is removed when the form is rendered, and the field has no options. Write `] >` in the expression instead.

### Backend validation

When an API consumer submits a subscription form, Gravitee validates every field on the backend before creating the subscription — not only in the browser. Invalid submissions are rejected with field-level error messages, so form constraints can't be bypassed by a misbehaving client. The same frontend error codes (`required`, `minLength`, `maxLength`, `pattern`) apply, and the backend additionally rejects `gmd-select`, `gmd-radio`, and `gmd-checkbox-group` submissions when the value isn't in the allowed options list. For a `gmd-select` with `multiple`, each value must be in the options. For a `gmd-select` with `add-tag`, values outside the options are accepted, and a single value can't contain a comma. The backend doesn't check the `pattern` of a `gmd-select`.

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
