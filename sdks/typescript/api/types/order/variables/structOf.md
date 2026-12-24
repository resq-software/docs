# Variable: structOf

> `const` **structOf**: \<`R`\>(`fields`) =&gt; [`Order`](../type-aliases/Order)\<`{ readonly [K in keyof R]: R[K] extends Order<infer A> ? A : never }`\>

Defined in: [packages/types/src/order.ts:991](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L991)

Build an order over an object from one order per field.

**When to use**

Use it when the fields already read in the precedence you want and the keys
are all non-numeric. When precedence matters at all, prefer
[combineAll](../functions/combineAll) — see the gotcha.

**Details**

Enumeration order of the field map **is** precedence order: the first field to
answer non-zero wins. Only the listed fields participate; extras on the
compared values are ignored.

**Gotchas**

`Object.keys` does not return keys in the order you wrote them. **Integer-like
keys come first, in ascending numeric order**, before string keys in insertion
order — so `structOf({ name: orderString, 2: orderNumber })` silently compares
`2` first. This is a JavaScript property-enumeration rule, not something this
function chooses, and it cannot be detected at the type level.

When precedence genuinely matters, say it out loud instead:
`combineAll([mapInput(orderNumber, (v) => v.rank), mapInput(orderString, (v) => v.name)])`
consults them in the order written, always.

There is deliberately no `recordOf` counterpart. A record has no canonical key
precedence, so any ordering over one would be an arbitrary choice dressed up
as a default. `equivalence.recordOf` exists because equivalence needs no
precedence at all — the asymmetry is principled.

**Example** (Rank, then name)

```ts doctest
import { orderNumber, orderString, structOf } from "@resq-systems/types/order";

const byRankThenName = structOf({ rank: orderNumber, name: orderString });

byRankThenName({ rank: 1, name: "b" }, { rank: 1, name: "a" }); // => 1
byRankThenName({ rank: 0, name: "z" }, { rank: 1, name: "a" }); // => -1
byRankThenName({ rank: 1, name: "a" }, { rank: 1, name: "a" }); // => 0
```

**Example** (An integer-like key jumps the queue)

```ts doctest
import { orderNumber, orderString, structOf } from "@resq-systems/types/order";

// Written name-first, but `Object.keys` yields ["2", "name"].
const surprising = structOf({ name: orderString, 2: orderNumber });

// `name` alone would answer -1; `2` answers 1 and is consulted first.
surprising({ name: "a", 2: 9 }, { name: "b", 2: 1 }); // => 1
```

## Type Parameters

### R

`R` *extends* `Readonly`\<`Record`\<`string`, [`Order`](../type-aliases/Order)\<`never`\>\>\>

The record of field orders.

## Parameters

### fields

`R`

Map from property name to the order for that property.

## Returns

[`Order`](../type-aliases/Order)\<`{ readonly [K in keyof R]: R[K] extends Order<infer A> ? A : never }`\>

An order over an object with those fields.

## See

 - [combineAll](../functions/combineAll)
 - [tupleOf](./tupleOf)

## Since

0.2.0
