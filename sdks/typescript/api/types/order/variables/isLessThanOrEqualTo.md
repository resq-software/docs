# Variable: isLessThanOrEqualTo

> `const` **isLessThanOrEqualTo**: \<`A`\>(`self`) =&gt; (`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/order.ts:1148](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1148)

"Is this value at or below the bound?" — as a [Predicate](../../predicate/type-aliases/Predicate).

**When to use**

Use it for inclusive upper limits: quotas, caps, "no later than".

**Details**

`self(value, that) <= 0`. Sign-based, curried only — see [isLessThan](./isLessThan).

**Example** (An inclusive cap)

```ts doctest
import { isLessThanOrEqualTo, orderNumber } from "@resq-systems/types/order";

const atMost10 = isLessThanOrEqualTo(orderNumber)(10);

atMost10(10); // => true
atMost10(11); // => false
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order defining "below".

## Returns

A function taking the bound and returning the predicate.

(`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

## See

[isLessThan](./isLessThan)

## Since

0.2.0
