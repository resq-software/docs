# Interface: Mailer\<Payload\>

Defined in: [packages/email-templates/src/mailer.tsx:208](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L208)

A composed set of templates: contract schema, decoder, registry, and renderer.

## Type Parameters

### Payload

`Payload` *extends* `object`

## Properties

### names

> `readonly` **names**: readonly `Payload`\[`"name"`\][]

Defined in: [packages/email-templates/src/mailer.tsx:216](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L216)

Every registered template name, in def order.

***

### registry

> `readonly` **registry**: `Record`\<`Payload`\[`"name"`\], [`EmailRegistryEntry`](./EmailRegistryEntry)\>

Defined in: [packages/email-templates/src/mailer.tsx:214](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L214)

name → &#123; subject, render &#125; for every template.

***

### schema

> `readonly` **schema**: `Codec`\<`Payload`, `unknown`, `never`\>

Defined in: [packages/email-templates/src/mailer.tsx:212](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L212)

The Effect Schema union describing every `{ name, to, data }` payload.

## Methods

### decode()

> **decode**(`input`): `Payload`

Defined in: [packages/email-templates/src/mailer.tsx:227](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L227)

Validate an untrusted payload against the contract union and return the
narrowed [Payload](#payload).

#### Parameters

##### input

`unknown`

Untrusted `{ name, to, data }` value from the boundary.

#### Returns

`Payload`

The validated, branded payload.

#### Throws

If `input` matches no template variant — bad
  `name`, a malformed/header-injecting `to`, missing marketing
  `unsubscribeUrl`, or `data` failing its schema.

***

### renderEmail()

> **renderEmail**(`input`, `options?`): `Promise`\<[`RenderedEmail`](./RenderedEmail)\>

Defined in: [packages/email-templates/src/mailer.tsx:243](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L243)

Validate then render a payload to `{ to, subject, html, text }`.

Validates via [decode](#decode) first, then renders headlessly through
`@react-email/render` — no browser, DOM, network, or clock — so it is safe in
queue workers and cron jobs. Pure and stateless: concurrent calls against one
mailer do not interfere, and there is no ordering guarantee between them. Does
not honour an `AbortSignal`.

#### Parameters

##### input

`unknown`

Untrusted payload to validate and render.

##### options?

[`RenderEmailOptions`](./RenderEmailOptions)

Optional per-render theme override.

#### Returns

`Promise`\<[`RenderedEmail`](./RenderedEmail)\>

A promise resolving to the rendered email.

#### Throws

As a rejected promise, when `input` fails
  validation (surfaced from [decode](#decode)).
