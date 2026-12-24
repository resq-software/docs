# Type Alias: IsEqual\<A, B\>

> **IsEqual**\<`A`, `B`\> = [`Equal`](../../testing/type-aliases/Equal)\<`A`, `B`\>

Defined in: [packages/types/src/logic.ts:634](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L634)

Strict type identity — `true` only when `A` and `B` are the *same* type, not
merely mutually assignable.

**When to use**

Use when the question is identity rather than compatibility: distinguishing
`any` from `unknown`, `{ a: 1 }` from `{ readonly a: 1 }`, or an optional
property from one typed `| undefined`. Use [IsMutuallyAssignable](./IsMutuallyAssignable) when
the question is really "can these be swapped at a call boundary?".

**Details**

A pure alias of the test kit's `Equal`, imported rather than reimplemented:
two competing identity checks in one package is a bug factory. It exists under
this name so the logic module's `Is*` prefix stays consistent across its
neighbors while `Equal` keeps reading as a test-kit name.

**Gotchas**

Known limitations, inherited from the conditional-identity trick it is built
on: intersections are compared structurally rather than after reduction (so
`IsEqual<{ a: 1 } & { b: 2 }, { a: 1; b: 2 }>` is `false`), and any comparison
with `any` on exactly one side is `false` by design.

**Example** (Detecting a modifier difference)

```ts doctest
import type { IsEqual } from "@resq-systems/types/logic";

const same: IsEqual<{ a: 1 }, { a: 1 }> = true;
// `readonly` is invisible to assignability but not to identity.
const modifierDiffers: IsEqual<{ a: 1 }, { readonly a: 1 }> = false;
```

## Type Parameters

### A

`A`

Left type.

### B

`B`

Right type.

## See

 - [IsMutuallyAssignable](./IsMutuallyAssignable)
 - `Equal` in `@resq-systems/types/testing`.

## Since

0.2.0
