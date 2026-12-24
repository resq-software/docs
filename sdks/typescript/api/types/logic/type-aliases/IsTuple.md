# Type Alias: IsTuple\<T, FixedOnly\>

> **IsTuple**\<`T`, `FixedOnly`\> = [`If`](./If)\<[`IsNever`](../../testing/type-aliases/IsNever)\<`T`\>, `false`, \[`T`\] *extends* \[infer Narrowed\] ? `number` *extends* `Narrowed`\[`"length"`\] ? [`If`](./If)\<`FixedOnly`, `false`, `IsVariadicShape`\<`Narrowed`\>\> : `true` : `false`\>

Defined in: [packages/types/src/logic.ts:927](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L927)

`true` when `T` is a tuple rather than an unbounded array.

**When to use**

Use before a recursive tuple traversal, which needs a statically known length
to terminate, and to reject a plain `T[]` at a boundary that requires
positional meaning.

**Details**

Variadic tuples such as `[1, ...number[]]` sit between the two: they have a
known element but a `number` length. Rather than silently pick a side, this
takes an explicit policy switch and defaults to the stricter, less surprising
answer — fixed length only. Loosening the policy must never turn a plain array
into a tuple, and does not.

**Example** (Choosing a variadic policy)

```ts doctest
import type { IsTuple } from "@resq-systems/types/logic";

const fixed: IsTuple<[1, 2]> = true;
const unbounded: IsTuple<number[]> = false;
// Variadic: excluded by default, included on request.
const variadicStrict: IsTuple<[1, ...number[]]> = false;
const variadicLoose: IsTuple<[1, ...number[]], false> = true;
```

## Type Parameters

### T

`T`

The type to interrogate.

### FixedOnly

`FixedOnly` *extends* `boolean` = `true`

When `true` (the default) a variadic tuple is **not** a
tuple. Pass `false` to count it as one.

## See

[IsPlainObject](./IsPlainObject)

## Since

0.2.0
