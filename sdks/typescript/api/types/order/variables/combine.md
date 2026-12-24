# Variable: combine

> `const` **combine**: \<`A`\>(`self`, `that`) =&gt; [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:486](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L486)

Order by the first, falling back to the second only on a tie.

**When to use**

Use it for two-level sorting — rank then name, priority then timestamp. For
three or more levels reach for [combineAll](../functions/combineAll), which short-circuits the
same way without nesting.

**Details**

Tests `!== 0`, so a non-canonical magnitude that reached the first order
through a cast still wins the comparison instead of falling through.

Data-first only. It passes all three conditions of the dual eligibility rule,
and is still not dualised: there is no `pipe` in this package and no data-last
call site for an order, so every dual signature would be a permanent
hand-written assertion with no caller. Adding one later is purely additive.

**Example** (Rank, then name)

```ts doctest
import { combine, mapInput, orderNumber, orderString } from "@resq-systems/types/order";

type Row = { readonly rank: number; readonly name: string };

const byRank = mapInput(orderNumber, (row: Row) => row.rank);
const byName = mapInput(orderString, (row: Row) => row.name);
const byRankThenName = combine(byRank, byName);

byRankThenName({ rank: 1, name: "a" }, { rank: 1, name: "b" }); // => -1
byRankThenName({ rank: 2, name: "a" }, { rank: 1, name: "b" }); // => 1
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The primary order.

### that

[`Order`](../type-aliases/Order)\<`A`\>

The tie-breaker.

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

An order consulting `that` only when `self` answers `0`.

## See

 - [combineAll](../functions/combineAll)
 - [alwaysEqual](./alwaysEqual)

## Since

0.2.0
