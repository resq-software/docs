# Type Alias: PhoneNumber

> **PhoneNumber** = `Brand`\<`string`, `"PhoneNumber"`\>

Defined in: [sanitize.ts:192](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L192)

A US-format phone number matching [PhoneNumberSchema](../variables/PhoneNumberSchema). Mint one by
narrowing through the [isValidPhone](../functions/isValidPhone) type guard. The brand asserts
the digit/separator shape only; it neither normalizes formatting nor
confirms the number is assigned.
