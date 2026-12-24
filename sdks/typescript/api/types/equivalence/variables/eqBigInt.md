# Variable: eqBigInt

> `const` **eqBigInt**: [`Equivalence`](../type-aliases/Equivalence)\<`bigint`\> = `strictEquals`

Defined in: [packages/types/src/equivalence.ts:673](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/equivalence.ts#L673)

`===` over bigints.

**When to use**

Use it for arbitrary-precision integers — ids, ledger amounts, nanosecond
timestamps — where [eqNumber](./eqNumber) would silently lose precision before the
comparison ever ran.

**Details**

Lawful. `bigint` has no `NaN` and no signed zero, so `===` is already a total
equivalence relation.

**Gotchas**

`1n` and `1` are different types and this relation accepts only the former.
Mixed-representation data must be normalized before it gets here: `==` would
have equated them, and `===` does not.

**Example** (BigInt equality)

```ts doctest
import { eqBigInt } from "@resq-systems/types/equivalence";

eqBigInt(1n, 1n); // => true
eqBigInt(1n, 2n); // => false
```

## See

[eqNumber](./eqNumber)

## Since

0.2.0
