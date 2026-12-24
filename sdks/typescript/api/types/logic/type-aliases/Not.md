# Type Alias: Not\<B\>

> **Not**\<`B`\> = [`If`](./If)\<`B`, `false`, `true`\>

Defined in: [packages/types/src/logic.ts:193](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L193)

Logical negation — `true` when the operand is not exactly `true`.

**When to use**

Use to invert a computed condition inside a generic bound, and as the building
block for the negated operators [Nand](./Nand), [Nor](./Nor), and
[BoolEqv](./BoolEqv).

**Details**

Inherits [If](./If)'s non-distributive behavior, so `Not<boolean>` is a
definite `true` rather than `boolean` — an unproven condition negates to
"true, it is not proven".

**Example** (Inverting a condition)

```ts doctest
import type { Not } from "@resq-systems/types/logic";

const negated: Not<true> = false;
const restored: Not<false> = true;
```

## Type Parameters

### B

`B` *extends* `boolean`

The operand.

## See

 - [If](./If)
 - [Nand](./Nand)
 - [Nor](./Nor)

## Since

0.2.0
