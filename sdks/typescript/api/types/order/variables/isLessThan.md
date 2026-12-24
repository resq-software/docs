# Variable: isLessThan

> `const` **isLessThan**: \<`A`\>(`self`) =&gt; (`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/order.ts:1076](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1076)

"Is this value strictly below the bound?" — as a [Predicate](../../predicate/type-aliases/Predicate).

**When to use**

Use it to turn an order into a rule that composes with the whole guard algebra
in `@resq-systems/types/predicate`: `and`, `or`, `allOf`, `anyOf`, `noneOf`,
`implies`, and every shape constructor accept the result directly.

**Details**

This is the bridge between the two modules, and the return type is annotated
`Predicate<A>` rather than a structurally-identical `(self: A) => boolean` so
the connection is **declared** rather than accidental.

Implemented as `self(value, that) < 0` — sign-based, never `=== -1`. Effect's
equivalent uses `=== -1`, which makes it magnitude-sensitive while its own
`min`, `max`, and `combine` are magnitude-tolerant: a comparator returning
`-5` there sorts correctly and then answers `false` here. That inconsistency
is the bug class this module refuses to inherit.

**Gotchas**

Returns a [Predicate](../../predicate/type-aliases/Predicate), never a `Refinement`. `x < 10` proves nothing
about the *type* of `x`, and handing back a refinement would be exactly the
unchecked lie the predicate module exists to eliminate.

Curried only, with no data-first form. A data-first `isLessThan(O)(value, that)`
would put the value under test in first position, which is the shape that makes
`.filter(fn)` dangerous — `Array.prototype.filter` invokes its callback with
`(value, index, array)`, and the index would be taken as the bound. The curried
result is a one-argument function and is safe there. For the two-value question
write `O(a, b) < 0` directly; it is shorter anyway.

**Example** (Composing with the guard algebra)

```ts doctest
import { isLessThan, orderNumber } from "@resq-systems/types/order";
import type { Predicate } from "@resq-systems/types/predicate";

const under10: Predicate<number> = isLessThan(orderNumber)(10);

under10(9); // => true
under10(10); // => false
const kept = [5, 10, 15].filter(under10); // => [5]
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order defining "below".

## Returns

A function taking the bound and returning the predicate.

(`that`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

## See

 - [isLessThanOrEqualTo](./isLessThanOrEqualTo)
 - [isGreaterThan](./isGreaterThan)
 - [isBetween](./isBetween)

## Since

0.2.0
