# Function: asBool()

> **asBool**(`v`, `context?`): `boolean`

Defined in: [packages/math/src/value.ts:152](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L152)

Extract the `boolean` from a `bool` value, or throw [SortError](../../error/classes/SortError).

## Parameters

### v

[`Value`](../type-aliases/Value)

The value to unwrap.

### context?

`string`

Optional description for the error message.

## Returns

`boolean`

The wrapped boolean.

## Throws

If `v` is not `bool`-sorted.
