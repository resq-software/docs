# Variable: min

> `const` **min**: \<`A`\>(`self`) =&gt; (`that`) =&gt; (`value`) =&gt; `A`

Defined in: [packages/types/src/order.ts:1296](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1296)

Select the lower of two values.

**When to use**

Use it to cap a value from above — `min(orderNumber)(limit)` is "no more than
`limit`" — and to fold a collection to its smallest member.

**Details**

Sign-based (`<= 0`), so a leaked magnitude still selects correctly.

**On a tie it returns the value under test**, the argument in the final
position — not the bound. That is the stability contract: folding a list with
this keeps the *first* of several equal candidates. It is observable whenever
two values compare equal without being identical, so it is pinned by a test
rather than only documented.

Curried on the order and then on the bound, for the same reason
[isLessThan](./isLessThan) is: it keeps the value under test out of a data-first first
position.

**Example** (Capping from above)

```ts doctest
import { min, orderNumber } from "@resq-systems/types/order";

const atMost10 = min(orderNumber)(10);

atMost10(4); // => 4
atMost10(42); // => 10
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order deciding which is lower.

## Returns

A function taking the other value, then the value under test.

(`that`) =&gt; (`value`) =&gt; `A`

## See

 - [max](./max)
 - [clamp](./clamp)

## Since

0.2.0
