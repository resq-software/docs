# Variable: orderBoolean

> `const` **orderBoolean**: [`Order`](../type-aliases/Order)\<`boolean`\>

Defined in: [packages/types/src/order.ts:730](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L730)

Boolean ordering: `false` before `true`.

**When to use**

Use it to push flagged records to one end of a list — combining it with an
`isArchived` projection sorts the live rows first.

**Details**

The direction follows the numeric coercion everyone already expects (`false`
is `0`, `true` is `1`). Reverse it with [reverse](./reverse) rather than defining a
second constant.

**Example** (Falsey first)

```ts doctest
import { orderBoolean } from "@resq-systems/types/order";

orderBoolean(false, true); // => -1
orderBoolean(true, true); // => 0
const sorted = [true, false, true].sort(orderBoolean); // => [false, true, true]
```

## See

[reverse](./reverse)

## Since

0.2.0
