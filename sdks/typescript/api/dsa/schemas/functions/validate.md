# Function: validate()

> **validate**\<`T`\>(`schema`, `input`): `T`\[`"Type"`\]

Defined in: [schemas.ts:177](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L177)

Decode `input` against `schema` synchronously, throwing on failure.

Use when the input is already trusted and you'd rather propagate
the error than handle it locally — typically inside a wrapping
try/catch or further up the call stack. For caller-friendly
handling use [validateSafe](./validateSafe) instead.

## Type Parameters

### T

`T` *extends* `AnySchema`

## Parameters

### schema

`T`

### input

`unknown`

## Returns

`T`\[`"Type"`\]

## Throws

The Effect parse error from `decodeUnknownSync`.
