# Type Alias: SSN

> **SSN** = `Brand`\<`string`, `"SSN"`\>

Defined in: [sanitize.ts:205](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L205)

A US Social Security Number matching [SSNSchema](../variables/SSNSchema). Mint one by
narrowing through the [isValidSSN](../functions/isValidSSN) type guard. The brand asserts
the `NNN-NN-NNNN` shape only — it does not validate area/group ranges or
confirm the number was ever issued. Treat any value as sensitive PII.
