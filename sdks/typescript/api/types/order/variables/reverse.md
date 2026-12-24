# Variable: reverse

> `const` **reverse**: \<`A`\>(`self`) =&gt; [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:440](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L440)

Flip an order so it sorts the other way.

**When to use**

Use it for descending sorts, and to derive "furthest first" from "nearest
first" without writing a second comparator.

**Details**

Swaps the arguments rather than negating the result, so a comparator that
leaked a magnitude through a cast still reverses correctly.

Effect v4 renamed v3's `Order.reverse` to `Order.flip` while keeping
`Ordering.reverse` under the old name, so it now ships two names for one
concept. This package uses `reverse`, only `reverse`, and has no
`Ordering`-level counterpart — a flat module cannot hold two exports with the
same name, and `reverse(O)` covers every case the scalar flip would.

**Example** (Descending)

```ts doctest
import { orderNumber, reverse } from "@resq-systems/types/order";

const descending = reverse(orderNumber);

descending(1, 2); // => 1
const sorted = [1, 3, 2].sort(descending); // => [3, 2, 1]
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order to flip.

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

The order that answers the opposite of `self` on every pair.

## Since

0.2.0
