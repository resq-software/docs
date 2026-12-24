# Variable: isGreaterThan

> `const` **isGreaterThan**: \<`A`\>(`self`) =&gt; (`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/order.ts:1114](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1114)

"Is this value strictly above the bound?" — as a [Predicate](../../predicate/type-aliases/Predicate).

**When to use**

Use it wherever [isLessThan](./isLessThan) applies, on the other side of the bound.

**Details**

`self(value, that) > 0`. Sign-based, curried only, returns a [Predicate](../../predicate/type-aliases/Predicate)
and never a `Refinement` — see [isLessThan](./isLessThan) for the full reasoning
behind all three.

**Example** (Filtering above a threshold)

```ts doctest
import { isGreaterThan, orderNumber } from "@resq-systems/types/order";

const over10 = isGreaterThan(orderNumber)(10);

over10(11); // => true
over10(10); // => false
const kept = [5, 10, 15].filter(over10); // => [15]
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order defining "above".

## Returns

A function taking the bound and returning the predicate.

(`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

## See

 - [isLessThan](./isLessThan)
 - [isGreaterThanOrEqualTo](./isGreaterThanOrEqualTo)

## Since

0.2.0
