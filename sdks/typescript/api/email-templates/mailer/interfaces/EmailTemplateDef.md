# Interface: EmailTemplateDef\<Name, DataSchema\>

Defined in: [packages/email-templates/src/mailer.tsx:65](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L65)

A template definition: its discriminant [EmailTemplateDef.name](#name-1), `data`
schema, subject builder, and React component.

`name` must be unique across the defs handed to [createMailer](../functions/createMailer) — it is the
payload union's discriminant, and a later def with a duplicate name silently
overwrites the earlier one in the registry (last write wins in
`Object.fromEntries`). `subject` and `Component` are only ever invoked with data
that has already cleared `data`'s schema at the decode boundary, so they may
treat every field as valid and should stay pure.

## Type Parameters

### Name

`Name` *extends* `string`

The literal template name (e.g. `"otp"`); the payload discriminant.

### DataSchema

`DataSchema` *extends* `Schema.Top`

The Effect Schema whose decoded `Type` is this template's `data`.

## Properties

### Component

> `readonly` **Component**: (`data`) =&gt; `ReactElement`

Defined in: [packages/email-templates/src/mailer.tsx:73](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L73)

Renders the email body from already-validated `data`.

#### Parameters

##### data

`DataSchema`\[`"Type"`\]

#### Returns

`ReactElement`

***

### data

> `readonly` **data**: `DataSchema`

Defined in: [packages/email-templates/src/mailer.tsx:69](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L69)

Effect Schema that validates this template's `data` at the decode boundary.

***

### name

> `readonly` **name**: `Name`

Defined in: [packages/email-templates/src/mailer.tsx:67](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L67)

Unique template name; the payload union's discriminant.

***

### subject

> `readonly` **subject**: (`data`) =&gt; `string`

Defined in: [packages/email-templates/src/mailer.tsx:71](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L71)

Builds the subject line from already-validated `data`. Should be pure.

#### Parameters

##### data

`DataSchema`\[`"Type"`\]

#### Returns

`string`
