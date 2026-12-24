# Type Alias: BoolXor\<A, B\>

> **BoolXor**\<`A`, `B`\> = [`If`](./If)\<`A`, [`Not`](./Not)\<`B`\>, [`If`](./If)\<`B`, `true`, `false`\>\>

Defined in: [packages/types/src/logic.ts:295](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L295)

Exclusive or — `true` when the operands differ.

**When to use**

Use to express "exactly one of these two, not both" in a generic bound — the
classic case being a pair of mutually exclusive configuration flags.

**Details**

Named `BoolXor` and deliberately **not** `Xor`, because `object.ts` already
exports `XOR` for the object-level exclusive or. Two exports differing only in
case is legal TypeScript and a genuine review and autocomplete hazard in a
package with a flat barrel. [BoolEqv](./BoolEqv) carries the same prefix for
symmetry, and is its negation.

**Example** (Requiring exactly one of two flags)

```ts doctest
import type { BoolXor } from "@resq-systems/types/logic";

const differ: BoolXor<true, false> = true;
const agree: BoolXor<true, true> = false;
```

## Type Parameters

### A

`A` *extends* `boolean`

Left operand.

### B

`B` *extends* `boolean`

Right operand.

## See

 - [BoolEqv](./BoolEqv)
 - `XOR` in `@resq-systems/types` for the object-level counterpart.

## Since

0.2.0
