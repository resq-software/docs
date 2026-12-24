# Variable: isBetween

> `const` **isBetween**: \<`A`\>(`self`) =&gt; (`options`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

Defined in: [packages/types/src/order.ts:1244](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1244)

"Does this value fall within the bounds?" — as a [Predicate](../../predicate/type-aliases/Predicate), inclusive
at both ends.

**When to use**

Use it for range checks over any ordered domain — dates inside a window,
versions inside a supported span, scores inside a band.

**Details**

`self(value, minimum) >= 0 && self(value, maximum) <= 0`. Sign-based, and
built from the comparisons directly rather than from [isLessThan](./isLessThan) so it
cannot inherit a magnitude sensitivity if those ever change.

Takes an options object rather than two positional bounds. `isBetween(O)(1, 10)`
reads identically whether it means `(minimum, maximum)` or `(maximum, minimum)`;
`{ minimum, maximum }` does not.

**Gotchas**

Not a synonym for `isInRange` in `@resq-systems/types/guards`. That one is a
**guard**: it narrows `unknown` to `number` and hard-codes numeric comparison.
This one is order-parametric over any `A` and returns a [Predicate](../../predicate/type-aliases/Predicate),
proving nothing about the value's type. Reach for `isInRange` at an `unknown`
boundary and for this everywhere else.

When `minimum` is above `maximum` the range is empty and every value answers
`false`. That falls out of the two comparisons rather than being special-cased,
and it deliberately does not throw.

**Example** (An inclusive band)

```ts doctest
import { isBetween, orderNumber } from "@resq-systems/types/order";

const inRange = isBetween(orderNumber)({ minimum: 1, maximum: 10 });

inRange(1); // => true
inRange(10); // => true
inRange(0); // => false
inRange(11); // => false

// Inverted bounds describe an empty range.
isBetween(orderNumber)({ minimum: 10, maximum: 1 })(5); // => false
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### self

[`Order`](../type-aliases/Order)\<`A`\>

The order defining the range.

## Returns

A function taking the bounds and returning the predicate.

(`options`) =&gt; [`Predicate`](../../predicate/type-aliases/Predicate)\<`A`\>

## See

 - [isGreaterThanOrEqualTo](./isGreaterThanOrEqualTo)
 - [clamp](./clamp)

## Since

0.2.0
