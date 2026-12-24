# Type Alias: And\<A, B\>

> **And**\<`A`, `B`\> = [`If`](./If)\<`A`, [`If`](./If)\<`B`, `true`, `false`\>, `false`\>

Defined in: [packages/types/src/logic.ts:229](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L229)

Logical conjunction — `true` only when both operands are exactly `true`.

**When to use**

Use to require two conditions at once in a generic constraint, or to fold two
`Is*` probes into a single definite answer.

**Details**

The inner `If<B, true, false>` rather than a bare `B` is what keeps a
`boolean` second argument from leaking through into the result. Without it,
`And<true, boolean>` would resolve to `boolean` and every downstream
`extends true` test would go soft.

**Example** (Requiring both conditions)

```ts doctest
import type { And } from "@resq-systems/types/logic";

const both: And<true, true> = true;
const missingOne: And<true, false> = false;
// An un-narrowed operand is normalized rather than leaked.
const unproven: And<true, boolean> = false;
```

## Type Parameters

### A

`A` *extends* `boolean`

Left operand.

### B

`B` *extends* `boolean`

Right operand.

## See

 - [Or](./Or)
 - [Nand](./Nand)
 - [AllTrue](./AllTrue)

## Since

0.2.0
