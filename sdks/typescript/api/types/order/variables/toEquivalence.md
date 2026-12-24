# Variable: toEquivalence

> `const` **toEquivalence**: \<`A`\>(`self`) =&gt; [`Equivalence`](../../equivalence/type-aliases/Equivalence)\<`A`\>

Defined in: [packages/types/src/order.ts:1449](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1449)

Derive the [Equivalence](../../equivalence/type-aliases/Equivalence) an order induces — its kernel.

**When to use**

Use it when you already have an order and need "are these the same?" —
deduplicating a sorted list, grouping adjacent equal runs, feeding
`equivalence.combine` — without writing a second definition that can drift
from the first.

**Details**

`(a, b) => self(a, b) === 0`. Because [Order](../type-aliases/Order) is antisymmetric and
transitive, the relation this produces is automatically reflexive, symmetric,
and transitive — the three equivalence laws — so the result is lawful by
construction for any lawful order.

It inherits every decision the order made. `toEquivalence(orderNumber)`
equates `0` with `-0` and `NaN` with `NaN`; `toEquivalence(orderDate)` equates
two distinct Invalid Dates.

Placed here rather than as an `equivalence.fromOrder` so that
`@resq-systems/types/equivalence` stays a zero-import leaf. The edge is
type-only either way; this direction is the one that keeps the leaf.

**Example** (The kernel of a numeric order)

```ts doctest
import { orderNumber, toEquivalence } from "@resq-systems/types/order";

const sameNumber = toEquivalence(orderNumber);

sameNumber(1, 1); // => true
sameNumber(0, -0); // => true
sameNumber(Number.NaN, Number.NaN); // => true
sameNumber(1, 2); // => false
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order to take the kernel of.

## Returns

[`Equivalence`](../../equivalence/type-aliases/Equivalence)\<`A`\>

The equivalence that holds exactly when the order answers `0`.

## See

[Order](../type-aliases/Order)

## Since

0.2.0
