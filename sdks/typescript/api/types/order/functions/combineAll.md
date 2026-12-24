# Function: combineAll()

> **combineAll**\<`A`\>(`collection`): [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:535](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L535)

Fold a collection of orders into one: the first non-zero answer wins.

**When to use**

Use it for any sort with three or more precedence levels, and use it whenever
precedence has to be **explicit** — it is the sanctioned alternative to
[structOf](../variables/structOf), whose precedence comes from key enumeration order and can
surprise you.

**Details**

Short-circuits: once an order answers non-zero the rest are not consulted. The
collection is materialised once when the combined order is built, so passing a
generator is safe and the resulting order is reusable.

An empty collection yields [alwaysEqual](../variables/alwaysEqual), which is the identity of
[combine](../variables/combine) and the only lawful answer.

**Example** (Explicit precedence, in the order you wrote it)

```ts doctest
import { combineAll, mapInput, orderNumber, orderString } from "@resq-systems/types/order";

type Row = { readonly rank: number; readonly name: string };

const precedence = combineAll<Row>([
  mapInput(orderNumber, (row: Row) => row.rank),
  mapInput(orderString, (row: Row) => row.name),
]);

precedence({ rank: 1, name: "b" }, { rank: 1, name: "a" }); // => 1
precedence({ rank: 0, name: "z" }, { rank: 1, name: "a" }); // => -1
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### collection

`Iterable`\<[`Order`](../type-aliases/Order)\<`A`\>\>

The orders, in precedence order.

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

An order consulting each in turn until one answers non-zero.

## See

 - [combine](../variables/combine)
 - [structOf](../variables/structOf)

## Since

0.2.0
