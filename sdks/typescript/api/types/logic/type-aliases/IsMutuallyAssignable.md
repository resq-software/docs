# Type Alias: IsMutuallyAssignable\<A, B\>

> **IsMutuallyAssignable**\<`A`, `B`\> = [`And`](./And)\<[`Extends`](./Extends)\<`A`, `B`\>, [`Extends`](./Extends)\<`B`, `A`\>\>

Defined in: [packages/types/src/logic.ts:724](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L724)

Mutual assignability — each type is assignable to the other.

**When to use**

Use when asserting **API compatibility** ("can these two be swapped at a call
boundary?") rather than identity ("are these the same type?").

**Details**

Strictly weaker than [IsEqual](./IsEqual): it ignores the `readonly` and optionality
differences that `Equal` detects. That is frequently the check you actually
want, and just as frequently not — pick deliberately.

**Example** (Compatibility versus identity)

```ts doctest
import type { IsEqual, IsMutuallyAssignable } from "@resq-systems/types/logic";

const swappable: IsMutuallyAssignable<{ a: 1 }, { readonly a: 1 }> = true;
// Contrast: identity sees the modifier.
const identical: IsEqual<{ a: 1 }, { readonly a: 1 }> = false;
```

## Type Parameters

### A

`A`

Left type.

### B

`B`

Right type.

## See

[IsEqual](./IsEqual)

## Since

0.2.0
