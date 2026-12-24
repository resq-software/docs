# Type Alias: EmailPayload

> **EmailPayload** = `ReturnType`\<*typeof* `resqMailer.decode`\>

Defined in: [packages/email-templates/src/contract.ts:31](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/contract.ts#L31)

The validated payload type for the built-in ResQ Systems templates — the
discriminated `{ name, to, data, category?, unsubscribeUrl? }` union, keyed by
[EmailName](./EmailName). Narrow on `name` to recover the matching `data` shape.
