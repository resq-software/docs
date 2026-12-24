# Interface: SendEmailInput

Defined in: [packages/email-templates/src/send/sender.ts:32](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L32)

Provider-agnostic input for sending a single email.

At least one of [SendEmailInput.html](#html) or [SendEmailInput.text](#text) should
be present, or the message has no body — the pipeline (`renderEmail`) always
supplies both. `to`, `cc`, and `bcc` accept one address or a list.

## Properties

### bcc?

> `optional` **bcc?**: `string` \| `string`[]

Defined in: [packages/email-templates/src/send/sender.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L44)

***

### cc?

> `optional` **cc?**: `string` \| `string`[]

Defined in: [packages/email-templates/src/send/sender.ts:43](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L43)

***

### from

> **from**: `string`

Defined in: [packages/email-templates/src/send/sender.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L34)

Verified sender address, e.g. "ResQ Systems &lt;ops@send.resq.software&gt;".

***

### headers?

> `optional` **headers?**: `Record`\<`string`, `string`\>

Defined in: [packages/email-templates/src/send/sender.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L48)

Extra headers, e.g. RFC 8058 `List-Unsubscribe` for marketing mail.

***

### html?

> `optional` **html?**: `string`

Defined in: [packages/email-templates/src/send/sender.ts:39](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L39)

HTML body; omit only if `text` is provided.

***

### idempotencyKey?

> `optional` **idempotencyKey?**: `string`

Defined in: [packages/email-templates/src/send/sender.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L46)

Stable key so Resend de-dupes identical sends for 24h.

***

### replyTo?

> `optional` **replyTo?**: `string` \| `string`[]

Defined in: [packages/email-templates/src/send/sender.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L42)

***

### subject

> **subject**: `string`

Defined in: [packages/email-templates/src/send/sender.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L37)

***

### text?

> `optional` **text?**: `string`

Defined in: [packages/email-templates/src/send/sender.ts:41](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L41)

Plain-text body; omit only if `html` is provided.

***

### to

> **to**: `string` \| `string`[]

Defined in: [packages/email-templates/src/send/sender.ts:36](https://github.com/resq-software/npm/blob/@resq-systems/email-templates@2.0.1/packages/email-templates/src/send/sender.ts#L36)

Primary recipient(s); at least one address.
