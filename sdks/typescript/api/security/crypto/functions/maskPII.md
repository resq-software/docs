# Function: maskPII()

> **maskPII**(`data`): [`Masked`](../type-aliases/Masked)

Defined in: [crypto.ts:297](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/crypto.ts#L297)

Mask an arbitrary PII string for safe logging — keeps the first two
and last two characters and replaces everything in between with
asterisks. Strings of length ≤ 4 are fully masked as `"****"`.

## Parameters

### data

`string`

Raw PII string.

## Returns

[`Masked`](../type-aliases/Masked)

Masked representation safe for logs.

## Example

```ts
maskPII("4242424242424242"); // → "42************42"
maskPII("AB12");              // → "****"
```
