# Function: toLatitude()

> **toLatitude**(`value`): `number` & `Brand`\<`"Latitude"`\>

Defined in: [schemas.ts:292](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L292)

Smart constructor for [Latitude](../type-aliases/Latitude).

## Parameters

### value

`number`

## Returns

`number` & `Brand`\<`"Latitude"`\>

## Throws

The Effect parse error when `value` is non-finite or outside the
  closed interval `[-90, 90]`.
