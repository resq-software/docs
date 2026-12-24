# Variable: isGreaterThanOrEqualTo

> `const` **isGreaterThanOrEqualTo**: \<`A`\>(`self`) =&gt; (`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/order.ts:1184](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1184)

"Is this value at or above the bound?" — as a [Predicate](../../predicate/type-aliases/Predicate).

**When to use**

Use it for inclusive lower limits: minimum balances, "no earlier than", age
gates.

**Details**

`self(value, that) >= 0`. Sign-based, curried only — see [isLessThan](./isLessThan).

**Example** (An inclusive floor)

```ts doctest
import { isGreaterThanOrEqualTo, orderNumber } from "@resq-systems/types/order";

const atLeast18 = isGreaterThanOrEqualTo(orderNumber)(18);

atLeast18(18); // => true
atLeast18(17); // => false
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

 - [isGreaterThan](./isGreaterThan)
 - [isBetween](./isBetween)

## Since

0.2.0
