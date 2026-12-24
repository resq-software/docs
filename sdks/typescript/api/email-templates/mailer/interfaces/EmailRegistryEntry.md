# Interface: EmailRegistryEntry

Defined in: [packages/email-templates/src/mailer.tsx:200](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L200)

A registry entry: the subject builder and component renderer for one template.

Both functions take `unknown` because the registry is keyed by name and has
erased each def's `data` type. They must only be called with data that has
already passed that template's schema (as [Mailer.renderEmail](./Mailer#renderemail) does after
[Mailer.decode](./Mailer#decode)); calling them with unvalidated data is unsound.

## Properties

### render

> **render**: (`data`) =&gt; `ReactElement`

Defined in: [packages/email-templates/src/mailer.tsx:204](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L204)

Renders the body element from validated `data` (typed `unknown` after name-erasure).

#### Parameters

##### data

`unknown`

#### Returns

`ReactElement`

***

### subject

> **subject**: (`data`) =&gt; `string`

Defined in: [packages/email-templates/src/mailer.tsx:202](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L202)

Builds the subject from validated `data` (typed `unknown` after name-erasure).

#### Parameters

##### data

`unknown`

#### Returns

`string`
