# Type Alias: If\<C, Then, Else\>

> **If**\<`C`, `Then`, `Else`\> = \[`C`\] *extends* \[`true`\] ? `Then` : `Else`

Defined in: [packages/types/src/logic.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L156)

Resolves to `Then` when the condition `C` is exactly `true`, and to `Else`
otherwise.

**When to use**

Use as the type-level ternary, and use it in preference to an inline
`C extends true ? Then : Else` anywhere `C` is a type parameter — the inline
form is the one that goes wrong. Every other operator in this module is built
from it.

**Details**

The tuple wrapping around `C` is the entire reason this exists rather than the
inline conditional. A bare check distributes over `boolean` — which is the
union `true | false` — and hands back `Then | Else`, so an unresolved
condition quietly widens the result instead of failing. `If` collapses that to
the `Else` branch.

`Then` and `Else` are arbitrary types, not just booleans; the boolean
operators below happen to instantiate them with `true` and `false`.

**Gotchas**

`If<boolean, A, B>` is `B`, never `A | B`. The rule is that an *unproven*
condition is not a true one. That is the safe reading — but if a `boolean`
reaches `If` because an upstream operator leaked instead of normalizing, the
symptom is a silently wrong `Else`, not an error. Normalize at the source.

**Example** (Choosing a branch on a proven condition)

```ts doctest
import type { If } from "@resq-systems/types/logic";

const chosen: If<true, string, number> = "value";
const otherwise: If<false, string, number> = 42;
// An un-narrowed `boolean` is not a proven `true`, so `Else` wins.
const unproven: If<boolean, string, number> = 42;
```

## Type Parameters

### C

`C` *extends* `boolean`

The condition. Only the literal `true` takes the `Then` branch.

### Then

`Then`

Result when `C` is `true`.

### Else

`Else`

Result when `C` is `false` or the un-narrowed `boolean`.

## See

 - [Not](./Not)
 - [And](./And)

## Since

0.2.0
