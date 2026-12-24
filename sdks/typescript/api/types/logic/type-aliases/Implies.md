# Type Alias: Implies\<A, B\>

> **Implies**\<`A`, `B`\> = [`If`](./If)\<`A`, [`If`](./If)\<`B`, `true`, `false`\>, `true`\>

Defined in: [packages/types/src/logic.ts:435](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L435)

Material implication — `A` implies `B`.

**When to use**

Use to encode a conditional requirement in a generic bound — "*if* the
parameter is a tuple, *then* it must also be readonly" — without splitting the
signature into two overloads.

**Details**

`false` in exactly one case, where the antecedent holds and the consequent does
not; a false antecedent is vacuously true. Implication is not symmetric —
[BoolEqv](./BoolEqv) is the two-way form.

**Example** (Encoding a conditional requirement)

```ts doctest
import type { Implies } from "@resq-systems/types/logic";

const holds: Implies<true, true> = true;
// The only falsifying case.
const broken: Implies<true, false> = false;
// A false antecedent is vacuously true.
const vacuous: Implies<false, false> = true;
```

## Type Parameters

### A

`A` *extends* `boolean`

Antecedent.

### B

`B` *extends* `boolean`

Consequent.

## See

 - [BoolEqv](./BoolEqv)
 - [Or](./Or)

## Since

0.2.0
