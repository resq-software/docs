# Function: maskEmail()

> **maskEmail**(`email`): [`Masked`](../type-aliases/Masked)

Defined in: [crypto.ts:322](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/crypto.ts#L322)

Mask an email address while preserving the domain — useful for
deduplication and support workflows where the domain is non-PII but
the local part identifies the user.

## Parameters

### email

`string`

Full email. Falls back to [maskPII](./maskPII) if the input
  does not contain a valid `local@domain` shape.

## Returns

[`Masked`](../type-aliases/Masked)

Masked email; e.g. `"j*****e@example.com"`.

## Example

```ts
maskEmail("jane@example.com"); // → "j**e@example.com"
maskEmail("ab@example.com");   // → "**@example.com"
maskEmail("not-an-email");     // → "no********il" (maskPII fallback)
```
