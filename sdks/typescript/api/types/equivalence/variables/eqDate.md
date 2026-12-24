# Variable: eqDate

> `const` **eqDate**: [`Equivalence`](../type-aliases/Equivalence)\<`Date`\>

Defined in: [packages/types/src/equivalence.ts:711](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L711)

Two `Date`s are equivalent when they denote the same instant.

**When to use**

Use it any time `Date`s are compared for sameness. `===` compares references
and answers `false` for two `Date`s built from the same timestamp, which is
almost never what the caller meant.

**Details**

Defined as `mapInput(eqNumber, (value) => value.getTime())`, so it inherits
[eqNumber](./eqNumber)'s `NaN` handling — and that inheritance has a visible
consequence: **two Invalid Dates are equivalent.** `getTime()` on an Invalid
Date is `NaN`, and `eqNumber` equates `NaN` with `NaN`. That is the lawful
answer — reflexivity demands an Invalid Date equal itself — and it groups all
Invalid Dates into a single class, which is the only total option.

Time zone is not part of the comparison: a `Date` is an instant, and the same
instant rendered in two zones is one value.

**Example** (Same instant, and Invalid Dates agree)

```ts doctest
import { eqDate } from "@resq-systems/types/equivalence";

eqDate(new Date(0), new Date(0)); // => true
eqDate(new Date(0), new Date(1)); // => false
eqDate(new Date("nope"), new Date("also nope")); // => true
```

## See

 - [eqNumber](./eqNumber)
 - [mapInput](./mapInput)

## Since

0.2.0
