# Variable: PIIRedactionOptionsSchema

> `const` **PIIRedactionOptionsSchema**: `Struct`\<\{ `redactCreditCards`: `optional`\<`Boolean`\>; `redactDates`: `optional`\<`Boolean`\>; `redactEmails`: `optional`\<`Boolean`\>; `redactIPs`: `optional`\<`Boolean`\>; `redactPhones`: `optional`\<`Boolean`\>; `redactSSN`: `optional`\<`Boolean`\>; \}\>

Defined in: [sanitize.ts:55](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L55)

Schema for the per-category toggles that drive [redactPII](../functions/redactPII).
