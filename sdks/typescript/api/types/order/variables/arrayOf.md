# Variable: arrayOf

> `const` **arrayOf**: \<`A`\>(`item`) =&gt; [`Order`](../type-aliases/Order)\<readonly `A`[]\>

Defined in: [packages/types/src/order.ts:912](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L912)

Lift an order over elements into the lexicographic order over arrays.

**When to use**

Use it to sort paths, key sequences, version segments, or any list where a
shorter prefix should come first.

**Details**

The standard lexicographic ordering, exactly as a dictionary works: compare
elementwise up to the shorter length, and if every one of those pairs is
equal, the shorter array sorts first. `[]` is therefore below everything, and
`[1]` is below `[1, 0]`.

**Gotchas**

Reads with plain indexing, so a **sparse** array's holes arrive as
`undefined`. If the element order cannot cope with `undefined` — most cannot —
densify first (`Array.from(sparse)`) rather than relying on this to notice.

**Example** (Shorter prefixes sort first)

```ts doctest
import { arrayOf, orderNumber } from "@resq-systems/types/order";

const byNumbers = arrayOf(orderNumber);

byNumbers([1, 2], [1, 3]); // => -1
byNumbers([1, 2], [1, 2, 0]); // => -1
byNumbers([2], [1, 9, 9]); // => 1
byNumbers([], []); // => 0
```

## Type Parameters

### A

`A`

The element type.

## Parameters

### item

[`Order`](../type-aliases/Order)\<`A`\>

The order over elements.

## Returns

[`Order`](../type-aliases/Order)\<readonly `A`[]\>

The lexicographic order over readonly arrays of `A`.

## See

[tupleOf](./tupleOf)

## Since

0.2.0
