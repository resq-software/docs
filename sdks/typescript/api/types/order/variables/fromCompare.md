# Variable: fromCompare

> `const` **fromCompare**: \<`A`\>(`compare`) =&gt; [`Order`](../type-aliases/Order)\<`A`\>

Defined in: [packages/types/src/order.ts:352](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/order.ts#L352)

Build an [Order](../type-aliases/Order) from a loose comparator that returns any `number`.

**When to use**

Use it for every comparator you did not write against [Ordering](../type-aliases/Ordering):
`localeCompare`, `a - b`, `Buffer.compare`, anything handed to you by a
library. This is **the** sanctioned crossing from `(a, b) => number` into this
module's vocabulary.

**Details**

Normalises by sign: negative becomes `-1`, positive becomes `1`, and
everything else — including `0`, `-0`, and `NaN` — becomes `0`.

Mapping `NaN` to `0` is deliberate, not an oversight. A `NaN` comparison
result is not an ordering at all: `NaN < 0` and `NaN > 0` are both false, so
there is no answer to recover. Collapsing to "equal" is the only *total*
response, and totality is a law of [Order](../type-aliases/Order). If a `NaN` result means your
comparator has a bug, catch it in the comparator — this function cannot.

**Gotchas**

Unlike [make](./make), there is no reference-equality fast path: your comparator
is called for identical values too. Comparators that already return `0` for
`compare(a, a)` — which is every correct one — are unaffected.

**Example** (Locale-aware string ordering, done safely)

```ts doctest
import { fromCompare } from "@resq-systems/types/order";

const byLocale = fromCompare<string>((self, that) => self.localeCompare(that));

byLocale("a", "b"); // => -1
byLocale("b", "a"); // => 1
byLocale("a", "a"); // => 0

const byAge = fromCompare<number>((self, that) => self - that);
byAge(30, 4); // => 1

// A `NaN` result is not an ordering; it collapses to `equal`.
const broken = fromCompare<number>(() => Number.NaN);
broken(1, 2); // => 0
```

## Type Parameters

### A

`A`

The type being ordered.

## Parameters

### compare

(`self`, `that`) =&gt; `number`

A comparator returning a negative, zero, or positive number.

## Returns

[`Order`](../type-aliases/Order)\<`A`\>

An order over `A` whose result is normalised to `-1 | 0 | 1`.

## See

 - [Order](../type-aliases/Order)
 - [make](./make)

## Since

0.2.0
