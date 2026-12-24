# Function: asNum()

> **asNum**(`v`, `context?`): `number`

Defined in: [packages/math/src/value.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L126)

Extract the `number` from a `num` value, or throw [SortError](../../error/classes/SortError).

## Parameters

### v

[`Value`](../type-aliases/Value)

The value to unwrap.

### context?

`string`

Optional description for the error message (e.g. operator name).

## Returns

`number`

The wrapped number.

## Throws

If `v` is not `num`-sorted.
