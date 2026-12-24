# Function: asFunc()

> **asFunc**(`v`, `context?`): `object`

Defined in: [packages/math/src/value.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/math@0.2.2/packages/math/src/value.ts#L165)

Extract the closure parts from a `func` value, or throw [SortError](../../error/classes/SortError).

## Parameters

### v

[`Value`](../type-aliases/Value)

The value to unwrap.

### context?

`string`

Optional description for the error message.

## Returns

`object`

The compiled body and captured closure.

### body

> `readonly` **body**: [`CompiledExpr`](../../ast/type-aliases/CompiledExpr)

### closure

> `readonly` **closure**: readonly [`Value`](../type-aliases/Value)[]

## Throws

If `v` is not `func`-sorted.
