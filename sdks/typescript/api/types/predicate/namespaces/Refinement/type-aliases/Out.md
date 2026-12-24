# Type Alias: Out\<G\>

> **Out**\<`G`\> = `G` *extends* (`value`) =&gt; `value is infer B` ? `B` : `never`

Defined in: [packages/types/src/predicate.ts:429](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L429)

Extract what a guard *proves* — `Refinement.Out<typeof isString>` is
`string`.

**When to use**

Use it whenever a result type has to be computed from a guard rather than
restated by hand. It is the extractor that makes the shape constructors
possible.

**Details**

Deliberately **distributive**: the conditional tests a bare `G`, not `[G]`.
Effect tuple-wraps its equivalent helper to suppress distribution over
unions, and copying that here would be a silent bug —
[Refinement.OutUnion](./OutUnion) and [Refinement.OutIntersection](./OutIntersection) are
defined as `Out<Gs[number]>`, so they *depend* on distributing over the union
of element types. Wrapping `G` in a tuple would quietly collapse the inferred
output of [allOf](../../../variables/allOf), [anyOf](../../../variables/anyOf), and [noneOf](../../../variables/noneOf) with nothing at the
declaration site noticing.

**Example** (Computing a result type from a guard)

```ts doctest
import { type Refinement } from "@resq-systems/types/predicate";
import { isString } from "@resq-systems/types/guards";

type S = Refinement.Out<typeof isString>;
type U = Refinement.Out<Refinement<unknown, 1 | 2>>;

const proven: S = "value";
const narrowed: U = 2;
```

## Type Parameters

### G

`G` *extends* [`Any`](./Any)

The guard to inspect.

## See

 - [Refinement.In](./In)
 - [Refinement.OutUnion](./OutUnion)
 - [Refinement.OutIntersection](./OutIntersection)

## Since

0.2.0
