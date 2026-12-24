# Variable: clamp

> `const` **clamp**: \<`A`\>(`self`) =&gt; (`options`) =&gt; (`value`) =&gt; `A`

Defined in: [packages/types/src/order.ts:1391](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L1391)

Constrain a value to an inclusive range.

**When to use**

Use it for gauges, progress fractions, scroll offsets — anywhere out-of-range
input should be pinned to the nearest bound rather than rejected.

**Details**

Inclusive at both ends, and a value already inside the range is returned
unchanged (the same reference, not a copy). Sign-based throughout.

Composed as "raise to the minimum, then lower to the maximum", which fixes the
behaviour when the bounds are inverted: with `minimum` above `maximum` the
result is **`maximum`**. That is documented rather than thrown — a clamp is
used in render paths and animation frames, where throwing turns a cosmetic
configuration mistake into a crash.

**Gotchas**

Takes an options object, not positional bounds. `@resq-systems/ui` has a
file-private positional `clamp(value, minimum, maximum)` in its attitude
indicator; the two are behaviourally the same for sane bounds but the
signatures are not interchangeable, and a mechanical swap would silently
reinterpret the arguments. Convert call sites deliberately if that module ever
adopts this one.

**Example** (Pinning to a unit interval)

```ts doctest
import { clamp, orderNumber } from "@resq-systems/types/order";

const toUnit = clamp(orderNumber)({ minimum: 0, maximum: 1 });

toUnit(-0.5); // => 0
toUnit(0.5); // => 0.5
toUnit(2); // => 1

// Inverted bounds resolve to `maximum` rather than throwing.
clamp(orderNumber)({ minimum: 10, maximum: 0 })(5); // => 0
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

A function taking the bounds, then the value to constrain.

(`options`) =&gt; (`value`) =&gt; `A`

## See

 - [min](./min)
 - [max](./max)
 - [isBetween](./isBetween)

## Since

0.2.0
