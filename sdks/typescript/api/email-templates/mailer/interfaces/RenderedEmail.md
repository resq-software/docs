# Interface: RenderedEmail

Defined in: [packages/email-templates/src/mailer.tsx:162](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L162)

The rendered, provider-ready email — the resolved output of
[Mailer.renderEmail](./Mailer#renderemail). `html` and `text` are two renderings of the *same*
message, so a provider may attach both as a multipart alternative.

## Properties

### html

> **html**: `string`

Defined in: [packages/email-templates/src/mailer.tsx:168](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L168)

The complete standalone HTML document for the email body.

***

### subject

> **subject**: `string`

Defined in: [packages/email-templates/src/mailer.tsx:166](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L166)

The subject line produced by the template's `subject` builder.

***

### text

> **text**: `string`

Defined in: [packages/email-templates/src/mailer.tsx:170](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L170)

The plain-text alternative rendering of the same body, for text-only clients.

***

### to

> **to**: `string` & `Brand`\<`"EmailAddress"`\>

Defined in: [packages/email-templates/src/mailer.tsx:164](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L164)

Validated recipient (branded [EmailAddress](../../schemas/variables/EmailAddress)), carried through from decode.
