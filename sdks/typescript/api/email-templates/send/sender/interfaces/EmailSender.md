# Interface: EmailSender

Defined in: [packages/email-templates/src/send/sender.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L68)

Port for an email transport. Implement this to plug in any provider (Resend,
SES, Postmark, SMTP); the rest of the package depends only on this interface.

## Methods

### send()

> **send**(`input`): `Promise`\<[`SendResult`](../type-aliases/SendResult)\>

Defined in: [packages/email-templates/src/send/sender.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L75)

Send one email. Implementations SHOULD normalize transport/API failures into
a `{ ok: false, error }` result rather than throwing (the bundled Resend
adapter does). `sendEmail` still guards against a throwing sender, but
honoring this contract keeps the failure `name`/`message` provider-accurate.

#### Parameters

##### input

[`SendEmailInput`](./SendEmailInput)

#### Returns

`Promise`\<[`SendResult`](../type-aliases/SendResult)\>
