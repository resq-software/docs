# Type Alias: MailerPayload\<Defs\>

> **MailerPayload**\<`Defs`\> = `PayloadFor`\<`Defs`\[`number`\]\>

Defined in: [packages/email-templates/src/mailer.tsx:143](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/mailer.tsx#L143)

The discriminated payload union for a tuple of template defs — one
`{ name, to, data, category?, unsubscribeUrl?, preferencesUrl? }` variant per def, discriminated
by the literal `name` field. Narrow a value with `payload.name` to recover the
matching `data` type.

## Type Parameters

### Defs

`Defs` *extends* readonly `AnyTemplateDef`[]

The `as const` tuple of template defs the union is built over.
