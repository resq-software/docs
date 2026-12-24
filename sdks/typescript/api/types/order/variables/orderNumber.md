# Variable: orderNumber

> `const` **orderNumber**: [`Order`](../type-aliases/Order)\<`number`\>

Defined in: [packages/types/src/order.ts:692](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L692)

Numeric ordering, with a defined answer for `NaN`.

**When to use**

Use it for every numeric sort, and as the base of [orderDate](./orderDate) and any
`mapInput` onto a numeric field.

**Details**

Three decisions worth stating, because `<` alone gives none of them:

- **`0` and `-0` are equal.** Reference equality already says so, and no sort
  should separate them.
- **All `NaN`s are equal to each other.** `NaN === NaN` is `false`, so without
  this the order would be non-reflexive and `sort` would be free to produce
  any permutation.
- **`NaN` sorts below every number**, including `-Infinity`. Totality is a law
  of [Order](../type-aliases/Order), so "incomparable" is not an available answer; putting the
  junk value at one end is the choice that keeps every real number in its
  correct relative position.

**Gotchas**

If `NaN` in your data means "missing" and you want it last, reverse the order
or project it to `Infinity` before comparing. Do not reach for a raw
subtraction comparator: `NaN - 1` is `NaN`, which sorts unpredictably.

**Example** (`NaN` sorts first and compares equal to itself)

```ts doctest
import { orderNumber } from "@resq-systems/types/order";

orderNumber(1, 2); // => -1
orderNumber(0, -0); // => 0
orderNumber(Number.NaN, Number.NaN); // => 0
orderNumber(Number.NaN, Number.NEGATIVE_INFINITY); // => -1
const sorted = [3, Number.NaN, 1].sort(orderNumber); // => [NaN, 1, 3]
```

## See

[orderDate](./orderDate)

## Since

0.2.0
