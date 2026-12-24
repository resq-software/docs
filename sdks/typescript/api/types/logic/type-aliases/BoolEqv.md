# Type Alias: BoolEqv\<A, B\>

> **BoolEqv**\<`A`, `B`\> = [`Not`](./Not)\<[`BoolXor`](./BoolXor)\<`A`, `B`\>\>

Defined in: [packages/types/src/logic.ts:399](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L399)

Logical equivalence — `true` when the operands agree, whether both are `true`
or both are `false`.

**When to use**

Use to require that two independently computed conditions move together — "the
field is nullable if and only if the column is nullable" — which is the shape a
consistency check between two probes takes.

**Details**

The negation of [BoolXor](./BoolXor), and the last two-operand operator needed for
the algebra here to be complete. It is equally `And<Implies<A, B>, Implies<B,
A&gt;&gt;` — "each implies the other" — which is the reading to reach for when the
operands are a precondition and a postcondition rather than two symmetric
flags.

Named `BoolEqv` rather than `Eqv` for symmetry with [BoolXor](./BoolXor), which
carries the prefix because `object.ts` already exports `XOR` into the same
flat barrel. Matching the pair beats saving four characters on one of them.

**Example** (Requiring two conditions to agree)

```ts doctest
import type { BoolEqv } from "@resq-systems/types/logic";

const bothTrue: BoolEqv<true, true> = true;
const bothFalse: BoolEqv<false, false> = true;
const disagree: BoolEqv<true, false> = false;
```

## Type Parameters

### A

`A` *extends* `boolean`

Left operand.

### B

`B` *extends* `boolean`

Right operand.

## See

 - [BoolXor](./BoolXor)
 - [Implies](./Implies)
 - eqv in `@resq-systems/types/predicate` for the value-level counterpart.

## Since

0.2.0
