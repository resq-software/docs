# Function: validateSafeText()

> **validateSafeText**(`input`): `boolean`

Defined in: [validators.ts:1042](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/validators.ts#L1042)

Refinement helper for `zod.string().refine(...)`, `effect/Schema.filter(...)`, or
any predicate-based validator. Equivalent to [isSafeInput](./isSafeInput) with defaults.

## Parameters

### input

`string`

String to test.

## Returns

`boolean`

`true` when no detector fires.
