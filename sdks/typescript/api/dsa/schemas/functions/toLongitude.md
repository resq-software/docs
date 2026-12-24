# Function: toLongitude()

> **toLongitude**(`value`): `number` & `Brand`\<`"Longitude"`\>

Defined in: [schemas.ts:302](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L302)

Smart constructor for [Longitude](../type-aliases/Longitude).

## Parameters

### value

`number`

## Returns

`number` & `Brand`\<`"Longitude"`\>

## Throws

The Effect parse error when `value` is non-finite or outside the
  closed interval `[-180, 180]`.
