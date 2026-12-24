# Type Alias: Email

> **Email** = `Brand`\<`string`, `"Email"`\>

Defined in: [sanitize.ts:177](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L177)

An email address that matches [EmailSchema](../variables/EmailSchema). Mint one by narrowing
through the [isValidEmail](../functions/isValidEmail) type guard. The brand guarantees only
syntactic well-formedness (including IDN/Punycode TLDs) — not that the
mailbox exists or is deliverable.
