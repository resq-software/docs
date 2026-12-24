# Variable: orderBigInt

> `const` **orderBigInt**: [`Order`](../type-aliases/Order)\<`bigint`\>

Defined in: [packages/types/src/order.ts:759](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L759)

Numeric ordering of `bigint`s.

**When to use**

Use it for identifiers, balances, and counters that exceed
`Number.MAX_SAFE_INTEGER`.

**Details**

`bigint` has no `NaN` and no `-0`, so this is the simplest instance in the
module: reference equality plus `<`.

**Example** (Beyond safe-integer range)

```ts doctest
import { orderBigInt } from "@resq-systems/types/order";

orderBigInt(1n, 2n); // => -1
orderBigInt(10n, 2n); // => 1
orderBigInt(9007199254740993n, 9007199254740993n); // => 0
```

## See

[orderNumber](./orderNumber)

## Since

0.2.0
