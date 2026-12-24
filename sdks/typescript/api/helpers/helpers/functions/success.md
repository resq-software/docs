# Function: success()

> **success**\<`T`\>(`value`): `Success`\<`T`\>

Defined in: [packages/helpers/src/helpers.ts:164](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/helpers.ts#L164)

Wrap a value in a Success branch. The returned object is frozen
so consumers cannot mutate `success`/`value` after the fact.

## Type Parameters

### T

`T`

## Parameters

### value

`T`

The value the operation produced.

## Returns

`Success`\<`T`\>

`{ success: true, value }` (frozen).
