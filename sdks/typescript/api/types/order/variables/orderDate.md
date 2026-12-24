# Variable: orderDate

> `const` **orderDate**: [`Order`](../type-aliases/Order)\<`Date`\>

Defined in: [packages/types/src/order.ts:800](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L800)

Chronological ordering of `Date`s.

**When to use**

Use it for timelines, log sorting, and any `createdAt` comparison.

**Details**

Defined as `mapInput(orderNumber, (date) => date.getTime())`, so it inherits
that instance's `NaN` policy exactly: an **Invalid Date** has a `NaN`
timestamp, therefore it sorts before every valid date and two Invalid Dates
compare equal. That is a defined, total answer rather than an accident — and
it means a parse failure surfaces as "suspiciously at the top of the list"
rather than as a nondeterministic sort.

Compares instants, not identity: two distinct `Date` objects for the same
millisecond answer `0`.

**Example** (Invalid Dates sort first and compare equal)

```ts doctest
import { orderDate } from "@resq-systems/types/order";

const early = new Date("2020-01-01T00:00:00.000Z");
const late = new Date("2024-01-01T00:00:00.000Z");
const invalid = new Date("nope");

orderDate(early, late); // => -1
orderDate(late, early); // => 1
orderDate(invalid, early); // => -1
orderDate(invalid, new Date("also nope")); // => 0
```

## See

 - [orderNumber](./orderNumber)
 - [mapInput](./mapInput)

## Since

0.2.0
