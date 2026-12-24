# Type Alias: IsSupertypeOf\<A, B\>

> **IsSupertypeOf**\<`A`, `B`\> = [`And`](./And)\<[`Extends`](./Extends)\<`B`, `A`\>, [`Not`](./Not)\<[`IsEqual`](./IsEqual)\<`A`, `B`\>\>\>

Defined in: [packages/types/src/logic.ts:692](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L692)

Proper supertype — the mirror of [IsSubtypeOf](./IsSubtypeOf).

**When to use**

Use to lock a variance assertion in a `*.test-d.ts` file, where the point is
that a type widened rather than stayed put.

**Example** (Locking a widening assertion)

```ts doctest
import type { IsSupertypeOf } from "@resq-systems/types/logic";

const widened: IsSupertypeOf<string, "a"> = true;
const unchanged: IsSupertypeOf<string, string> = false;
```

## Type Parameters

### A

`A`

The candidate supertype.

### B

`B`

The candidate subtype.

## See

[IsSubtypeOf](./IsSubtypeOf)

## Since

0.2.0
