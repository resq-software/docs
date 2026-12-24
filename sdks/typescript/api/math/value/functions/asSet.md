# Function: asSet()

> **asSet**(`v`, `context?`): `ReadonlySet`\<`number`\>

Defined in: [packages/math/src/value.ts:139](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L139)

Extract the `ReadonlySet<number>` from a `set` value, or throw [SortError](../../error/classes/SortError).

## Parameters

### v

[`Value`](../type-aliases/Value)

The value to unwrap.

### context?

`string`

Optional description for the error message.

## Returns

`ReadonlySet`\<`number`\>

The wrapped set.

## Throws

If `v` is not `set`-sorted.
