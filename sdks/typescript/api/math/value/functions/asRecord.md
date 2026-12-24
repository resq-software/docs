# Function: asRecord()

> **asRecord**(`v`, `context?`): `Readonly`\<`Record`\<`string`, [`Value`](../type-aliases/Value)\>\>

Defined in: [packages/math/src/value.ts:184](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L184)

Extract the record dictionary from a `record` value, or throw [SortError](../../error/classes/SortError).

## Parameters

### v

[`Value`](../type-aliases/Value)

The value to unwrap.

### context?

`string`

Optional description for the error message.

## Returns

`Readonly`\<`Record`\<`string`, [`Value`](../type-aliases/Value)\>\>

The wrapped record dictionary.

## Throws

If `v` is not `record`-sorted.
