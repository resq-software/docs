# Variable: eqNumber

> `const` **eqNumber**: [`Equivalence`](../type-aliases/Equivalence)\<`number`\>

Defined in: [packages/types/src/equivalence.ts:608](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L608)

Numeric equality with `NaN` equal to itself.

**When to use**

Use it for **every** numeric domain in preference to `eqStrict<number>()`. A
`NaN` that is not equal to itself eventually puts a value into a collection
that can never be found again, and this is the cheapest place to close that.

**Details**

The body is `make((self, that) => Number.isNaN(self) && Number.isNaN(that))`,
which reads as nonsense until you account for the constructor. [make](./make)
has already answered `true` for every pair that is `===` — which is every pair
of equal numbers **and** the pair `(0, -0)`. The only pairs that reach the body
are ones `===` rejected, and the only such pair that should still be
equivalent is `NaN` against `NaN`. So the body handles exactly the case `===`
cannot, and nothing else.

The result is lawful over the entire domain, `NaN` included — reflexive
because either `self === self` or both sides are `NaN`.

`0` and `-0` are equivalent here, because `0 === -0`. Use [eqSameValue](./eqSameValue)
when that distinction matters, and see its table for the three-way comparison.

**Example** (`NaN` is reflexive, the zeroes are one value)

```ts doctest
import { eqNumber } from "@resq-systems/types/equivalence";

eqNumber(1, 1); // => true
eqNumber(1, 2); // => false
eqNumber(Number.NaN, Number.NaN); // => true
eqNumber(0, -0); // => true
```

## See

 - [eqStrict](./eqStrict)
 - [eqSameValue](./eqSameValue)

## Since

0.2.0
