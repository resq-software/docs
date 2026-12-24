# Type Alias: OutUnion\<Gs\>

> **OutUnion**\<`Gs`\> = [`Out`](./Out)\<`Gs`\[`number`\]\>

Defined in: [packages/types/src/predicate.ts:466](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L466)

The union of everything a tuple of guards can prove — the output type
[anyOf](../../../variables/anyOf) and [noneOf](../../../variables/noneOf) are built on.

**When to use**

Use it when a combinator accepts *any* of several guards and the caller
should get the exact union back rather than a widened supertype.

**Details**

`Gs[number]` is the union of the tuple's element types, and
[Refinement.Out](./Out) distributes over it. The empty tuple is safe:
`Gs[number]` is `never`, and a distributive conditional over `never` is
`never`.

**Example** (The union two guards prove)

```ts doctest
import { type Refinement } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

type T = Refinement.OutUnion<[typeof isString, typeof isNumber]>;

const witness: T = "value";
const alsoWitness: T = 1;
```

## Type Parameters

### Gs

`Gs` *extends* readonly [`Any`](./Any)[]

A tuple of guards.

## See

 - [Refinement.Out](./Out)
 - [Refinement.OutIntersection](./OutIntersection)

## Since

0.2.0
