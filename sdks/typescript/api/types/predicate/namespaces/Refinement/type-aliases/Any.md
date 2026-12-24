# Type Alias: Any

> **Any** = [`Refinement`](../../../type-aliases/Refinement)\<`any`, `any`\>

Defined in: [packages/types/src/predicate.ts:344](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/predicate.ts#L344)

The constraint slot for "some guard, types unimportant".

**When to use**

Use it as the bound on [Refinement.OutUnion](./OutUnion) and
[Refinement.OutIntersection](./OutIntersection), and on any tuple of guards whose domains
are heterogeneous.

**Details**

Same contravariance argument as [Predicate.Any](../../Predicate/type-aliases/Any): `Refinement<any, any>`
accepts every guard, including branded and generic ones, and the `any` never
reaches a result type because [Refinement.Out](./Out) re-extracts the real
proof.

**Gotchas**

Deliberately **not** the bound on the shape constructors. [structOf](../../../variables/structOf)
and [tupleOf](../../../variables/tupleOf) invoke their guards with values read out of an `unknown`,
so a bound that admits a `Refinement<string, …>` lets a call promise an input
the guard never agreed to take, and the "validator" throws on exactly the
malformed payload it exists to reject. Those take [TypeGuard](../../../type-aliases/TypeGuard).

**Example** (Holding guards over unrelated domains)

```ts doctest
import { type Refinement } from "@resq-systems/types/predicate";
import { isNumber, isString } from "@resq-systems/types/guards";

const witness: readonly Refinement.Any[] = [isString, isNumber];
```

## See

[Predicate.Any](../../Predicate/type-aliases/Any)

## Since

0.2.0
