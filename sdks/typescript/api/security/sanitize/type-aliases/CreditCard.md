# Type Alias: CreditCard

> **CreditCard** = `Brand`\<`string`, `"CreditCard"`\>

Defined in: [sanitize.ts:221](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/sanitize.ts#L221)

A card number matching the [CreditCardSchema](../variables/CreditCardSchema) pattern (13–16 digits
with optional group separators). No exported type guard mints this brand;
decode [CreditCardSchema](../variables/CreditCardSchema) directly at the boundary. The pattern is a
shape check only — it performs **no** Luhn checksum and does not identify
the issuer. Treat any value as sensitive PII.
