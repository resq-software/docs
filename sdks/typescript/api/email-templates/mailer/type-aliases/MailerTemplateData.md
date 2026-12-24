# Type Alias: MailerTemplateData\<Defs, Name\>

> **MailerTemplateData**\<`Defs`, `Name`\> = `Extract`\<[`MailerPayload`](./MailerPayload)\<`Defs`\>, \{ `name`: `Name`; \}\>\[`"data"`\]

Defined in: [packages/email-templates/src/mailer.tsx:152](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L152)

The `data` type for a given template name within a set of defs — the `data`
field of the [MailerPayload](./MailerPayload) variant whose discriminant equals `Name`.

## Type Parameters

### Defs

`Defs` *extends* readonly `AnyTemplateDef`[]

The tuple of template defs the payload union is built over.

### Name

`Name` *extends* [`MailerPayload`](./MailerPayload)\<`Defs`\>\[`"name"`\]

The literal `name` selecting a single variant's `data` shape.
