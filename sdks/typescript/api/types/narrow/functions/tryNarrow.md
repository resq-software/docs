# Function: tryNarrow()

> **tryNarrow**\<`A`, `B`\>(`value`, `guard`): `B` \| `undefined`

Defined in: [packages/types/src/narrow.ts:703](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/narrow.ts#L703)

Narrow or get `undefined`.

**When to use**

Use when the *reason* for failure is irrelevant and you just want a default —
it pairs directly with `??`, which [parse](./parse)'s result object does not.

**Details**

Lighter than [parse](./parse) for that common case: no allocation of a result
envelope, no [NarrowError](../classes/NarrowError) constructed for a value you were always going
to replace.

The `./filter` module's point-free equivalent is
`toUndefined(fromPredicate(guard))`, giving the identity:

    tryNarrow(value, guard) ≡ toUndefined(fromPredicate(guard))(value)

Both spellings exist on purpose. This one takes the value first, allocates
nothing, and pairs with `??`; the filter form is a deferred function value you
hand to a pipeline. As with [parse](./parse), the identity is pinned by a case
table in `filter.test.ts` rather than by a shared implementation, so the edge
from `filter.ts` into this module stays type-only.

**Example** (Falling back when stored input no longer matches the union)

```ts doctest
import { tryNarrow } from "@resq-systems/types/narrow";

type Theme = "light" | "dark";
const isTheme = (value: unknown): value is Theme =>
  value === "light" || value === "dark";

const stored: unknown = "solarized";
const theme = tryNarrow(stored, isTheme) ?? "dark"; // => "dark"
```

## Type Parameters

### A

`A`

The input (wide) type.

### B

`B`

The narrowed type.

## Parameters

### value

`A`

The value to check.

### guard

[`Refinement`](../../predicate/type-aliases/Refinement)\<`A`, `B`\>

The refinement that decides.

## Returns

`B` \| `undefined`

`value` as `B`, or `undefined`. Never throws.

## See

 - [parse](./parse) — when you need the reason.
 - [ensure](./ensure) — when failure should stop the program.

## Since

0.2.0
