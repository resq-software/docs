# Type Alias: Ordering

> **Ordering** = `-1` \| `0` \| `1`

Defined in: [packages/types/src/order.ts:142](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L142)

The three answers a comparison may give: `-1` (before), `0` (equal), `1`
(after).

**When to use**

Use it as the return type of any hand-written comparison, and as the
annotation on a variable holding one. Prefer it over `number` wherever the
value is genuinely a comparison result rather than a magnitude.

**Details**

Lives in this module rather than one of its own: a three-member union does not
earn an entry point. The narrowness is the entire point — it is what makes the
compiler reject `(a, b) => a.age - b.age`, which is a perfectly good `sort`
comparator and a broken `Order`.

**Gotchas**

`String.prototype.localeCompare` is specified to return a *negative, zero, or
positive* number, not `-1 | 0 | 1`, and the actual magnitude varies by engine
and locale. Never write `a.localeCompare(b) as Ordering` — the cast compiles
and the value can be `-2`. Route it through [fromCompare](../variables/fromCompare), which is the
only sanctioned crossing from a loose comparator.

**Example** (The narrow type rejects a subtraction comparator)

```ts doctest
import { type Order, orderNumber, type Ordering } from "@resq-systems/types/order";

const result: Ordering = orderNumber(1, 2); // => -1

// @ts-expect-error — `a - b` is a `number`, not an `Ordering`.
const bad: Order<number> = (a, b) => a - b;
```

## See

 - [Order](./Order)
 - [fromCompare](../variables/fromCompare)

## Since

0.2.0
