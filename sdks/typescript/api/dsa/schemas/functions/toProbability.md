# Function: toProbability()

> **toProbability**(`value`): `number` & `Brand`\<`"Probability"`\>

Defined in: [schemas.ts:282](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L282)

Smart constructor for [Probability](../type-aliases/Probability). Decodes `value`, throwing a
schema error when it is non-finite or outside the open interval `(0, 1)`.

## Parameters

### value

`number`

## Returns

`number` & `Brand`\<`"Probability"`\>

## Throws

The Effect parse error when `value` is out of range.
