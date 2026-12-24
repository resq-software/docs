# Variable: tupleOf

> `const` **tupleOf**: \<`T`\>(`elements`) =&gt; [`Order`](../type-aliases/Order)\<`{ readonly [K in keyof T]: T[K] extends Order<infer A> ? A : never }`\>

Defined in: [packages/types/src/order.ts:851](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L851)

Build an order over a tuple from one order per position.

**When to use**

Use it when position carries meaning — a `[lastName, firstName]` pair, a
`[major, minor, patch]` version, a `[lat, lon]` coordinate.

**Details**

Compares positionally, left to right, and returns the first non-zero answer.
Element types are recovered from the orders, so
`tupleOf([orderString, orderNumber])` infers `Order<readonly [string, number]>`
rather than `Order<readonly (string | number)[]>`.

**Gotchas**

**No length check**, unlike `equivalence.tupleOf`, which does check. The
asymmetry is deliberate: a tuple *type* has fixed arity, so for a
correctly-typed input the check can never fail and would only cost a
comparison per call. An equivalence is far more often handed arrays that were
widened somewhere upstream, where the check earns its place. The two sit side
by side and behave differently — which is why this note exists on both.

**Example** (Surname, then age)

```ts doctest
import { orderNumber, orderString, tupleOf } from "@resq-systems/types/order";

const byPair = tupleOf([orderString, orderNumber]);

byPair(["a", 2], ["a", 1]); // => 1
byPair(["a", 1], ["b", 0]); // => -1
byPair(["a", 1], ["a", 1]); // => 0
```

## Type Parameters

### T

`T` *extends* readonly [`Order`](../type-aliases/Order)\<`never`\>[]

The tuple of positional orders.

## Parameters

### elements

`T`

One order per position, in precedence order.

## Returns

[`Order`](../type-aliases/Order)\<`{ readonly [K in keyof T]: T[K] extends Order<infer A> ? A : never }`\>

An order over the tuple of the corresponding element types.

## See

 - [arrayOf](./arrayOf)
 - [structOf](./structOf)

## Since

0.2.0
