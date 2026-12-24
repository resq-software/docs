# Type Alias: IsSubtypeOf\<A, B\>

> **IsSubtypeOf**\<`A`, `B`\> = [`And`](./And)\<[`Extends`](./Extends)\<`A`, `B`\>, [`Not`](./Not)\<[`IsEqual`](./IsEqual)\<`A`, `B`\>\>\>

Defined in: [packages/types/src/logic.ts:667](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L667)

Proper subtype — `A` is assignable to `B` *and* is not the same type.

**When to use**

Use when asserting that a refinement actually refined something. Plain
assignability is reflexive and would happily pass for a no-op.

**Details**

Composed as `And<Extends<A, B>, Not<IsEqual<A, B>>>`, so it inherits
[IsEqual](./IsEqual)'s identity semantics — two mutually assignable types differing
only in a `readonly` modifier count as *proper* subtypes of each other.

**Example** (Proving a refinement narrowed)

```ts doctest
import type { IsSubtypeOf } from "@resq-systems/types/logic";

const narrowed: IsSubtypeOf<"a", string> = true;
// Equal is not *proper*.
const noop: IsSubtypeOf<string, string> = false;
```

## Type Parameters

### A

`A`

The candidate subtype.

### B

`B`

The candidate supertype.

## See

 - [IsSupertypeOf](./IsSupertypeOf)
 - [Extends](./Extends)

## Since

0.2.0
