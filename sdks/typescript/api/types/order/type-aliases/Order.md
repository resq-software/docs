# Type Alias: Order\<A\>

> **Order**\<`A`\> = (`self`, `that`) =&gt; [`Ordering`](./Ordering)

Defined in: [packages/types/src/order.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L208)

A total order over `A`: given any two values it says which comes first.

**When to use**

Use it as the parameter type wherever a function takes "how to sort these" —
a sort, a priority queue, a range check, a bounded clamp — and as the return
type of anything that builds one.

**Details**

The laws, all of which the exported instances satisfy and all of which are
exercised by this module's tests:

- **Total (connex)** — every pair yields one of `-1`, `0`, `1`. There is no
  "incomparable"; that is why [orderNumber](../variables/orderNumber) has to take a position on
  `NaN` rather than propagating it.
- **Reflexive** — `O(a, a) === 0`. [make](../variables/make) forces this structurally.
- **Antisymmetric** — `O(a, b) === 0` exactly when `O(b, a) === 0`, and
  `O(a, b) < 0` exactly when `O(b, a) > 0`.
- **Transitive** — `O(a, b) <= 0` and `O(b, c) <= 0` imply `O(a, c) <= 0`.

`in A` marks the parameter contravariant, which is a checked assertion rather
than an optimisation: an `A` appearing in output position becomes an error
here instead of a surprise at a call site.

Biome's `useShorthandFunctionType` offers to rewrite this interface into a type
alias. The rewrite is *declined*, not suppressed — it reports as an info and
does not gate `biome check` — for the same house-style reason recorded on
`predicate.Predicate`: `Predicate`, `Refinement`, and `Equivalence` are all
declared this way, and a lone type alias here would read as an accident. Note
that `biome check --write` applies it as a "safe" fix, so if this line ever
comes back as `export type Order<in A> = ...`, that is what happened.

**Widening to a loose comparator is free.** `-1 | 0 | 1` is a subtype of
`number`, so an `Order<T>` is assignable to `Array.prototype.sort`'s
comparator parameter and to `@resq-systems/dsa`'s
`CompareFn<T> = (a: T, b: T) => number` with no adapter and no import in
either direction. There is deliberately no `toCompare` export: an identity
function whose only job is to be greppable is not worth a name.

**Gotchas**

The reverse direction is *not* free, and that is the point. A `CompareFn<T>`
is not an `Order<T>`; TypeScript rejects the assignment. Do not defeat it with
a cast — use [fromCompare](../variables/fromCompare), which normalises the sign.

**Example** (An order is already a `sort` comparator)

```ts doctest
import { orderNumber } from "@resq-systems/types/order";

const compare: (a: number, b: number) => number = orderNumber;
const sorted = [3, 1, 2].sort(compare); // => [1, 2, 3]
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

`A`

### that

`A`

## Returns

[`Ordering`](./Ordering)

## See

 - [Ordering](./Ordering)
 - [make](../variables/make)
 - [fromCompare](../variables/fromCompare)

## Since

0.2.0
