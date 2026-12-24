# Interface: SendEmailOptions

Defined in: [packages/email-templates/src/send/send-email.ts:31](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/send-email.ts#L31)

Delivery options for [sendEmail](../functions/sendEmail) — everything the render step can't supply.

## Properties

### from

> **from**: `string`

Defined in: [packages/email-templates/src/send/send-email.ts:33](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/send-email.ts#L33)

Verified sender address, e.g. "ResQ Systems &lt;updates@send.resq.software&gt;".

***

### headers?

> `optional` **headers?**: `Record`\<`string`, `string`\>

Defined in: [packages/email-templates/src/send/send-email.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/send-email.ts#L39)

Extra headers passed through to the sender.

***

### idempotencyKey?

> `optional` **idempotencyKey?**: `string`

Defined in: [packages/email-templates/src/send/send-email.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/send-email.ts#L37)

Stable key so Resend de-dupes identical sends for 24h.

***

### replyTo?

> `optional` **replyTo?**: `string` \| `string`[]

Defined in: [packages/email-templates/src/send/send-email.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/send-email.ts#L35)

Reply-To address(es); absent means the provider default applies.
