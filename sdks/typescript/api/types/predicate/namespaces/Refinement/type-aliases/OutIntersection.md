# Type Alias: OutIntersection\<Gs\>

> **OutIntersection**\<`Gs`\> = [`UnionToIntersection`](../../../../collection/type-aliases/UnionToIntersection)\<[`Out`](./Out)\<`Gs`\[`number`\]\>\>

Defined in: [packages/types/src/predicate.ts:503](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L503)

The intersection of everything a tuple of guards proves — the output type
[allOf](../../../variables/allOf) is built on.

**When to use**

Use it when a combinator requires *every* guard to pass and the caller should
get all of the proofs at once.

**Details**

The empty-tuple case is safe rather than catastrophic: `Out<never>` is
`never`, and `UnionToIntersection<never>` resolves to `unknown` (an `infer`
with no candidates), so intersecting it is a no-op instead of collapsing the
whole thing to `never`.

**Example** (The intersection two guards prove)

```ts doctest
import { type Refinement, type TypeGuard } from "@resq-systems/types/predicate";

type T = Refinement.OutIntersection<
  [TypeGuard<{ id: string }>, TypeGuard<{ n: number }>]
>;

const witness: T = { id: "a", n: 1 };
```

## Type Parameters

### Gs

`Gs` *extends* readonly [`Any`](./Any)[]

A tuple of guards.

## See

 - [Refinement.Out](./Out)
 - [Refinement.OutUnion](./OutUnion)

## Since

0.2.0
