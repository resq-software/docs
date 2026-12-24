# Function: isNonNullish()

> **isNonNullish**\<`T`\>(`value`): value is Exclude\<T, null \| undefined\>

Defined in: [packages/types/src/guards.ts:740](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L740)

Narrow away both `null` and `undefined` — the highest-traffic guard in any
codebase, mostly via `.filter(isNonNullish)`.

**When to use**

Use whenever "present" is the only distinction that matters and you do not care
which flavour of absence you are dropping.

**Details**

Migrated verbatim from `@resq-systems/helpers`. The predicate is deliberately
`Exclude<T, null | undefined>` and **not** `NonNullable<T>`: for `T = unknown`
those are different types (`NonNullable<unknown>` is `{}`, `Exclude<unknown, …>`
is `unknown`), so swapping them would silently break every caller who guards an
`unknown`.

**Example** (Compacting a projection)

```ts doctest
import { isNonNullish } from "@resq-systems/types/guards";

const rows: { id: string | null }[] = [{ id: "a" }, { id: null }, { id: "b" }];

rows.map((row) => row.id).filter(isNonNullish); // => ["a", "b"]
```

## Type Parameters

### T

`T`

The input type.

## Parameters

### value

`T`

The value to test.

## Returns

value is Exclude\<T, null \| undefined\>

`true` when `value` is neither `null` nor `undefined`.

## See

 - [isNullish](./isNullish)
 - [isDefined](./isDefined)
 - [isNonNull](./isNonNull)

## Since

0.2.0
