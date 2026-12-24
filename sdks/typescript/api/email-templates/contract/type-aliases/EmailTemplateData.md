# Type Alias: EmailTemplateData\<N\>

> **EmailTemplateData**\<`N`\> = `Extract`\<[`EmailPayload`](./EmailPayload), \{ `name`: `N`; \}\>\[`"data"`\]

Defined in: [packages/email-templates/src/contract.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/contract.ts#L49)

The `data` shape for a given built-in template name — the `data` field of the
[EmailPayload](../variables/EmailPayload) variant whose discriminant equals `N`.

## Type Parameters

### N

`N` *extends* [`EmailName`](./EmailName)

The template name selecting a single variant's `data` shape.
