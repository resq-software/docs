# Type Alias: Nor\<A, B\>

> **Nor**\<`A`, `B`\> = [`Not`](./Not)\<[`Or`](./Or)\<`A`, `B`\>\>

Defined in: [packages/types/src/logic.ts:357](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L357)

Negated disjunction — `true` only when **neither** operand is `true`.

**When to use**

Use to assert that two conditions both fail — "this is neither an array nor a
function" — without spelling out a nested negation.

**Details**

`Nor<A, B>` is exactly `Not<Or<A, B>>`, and by De Morgan equals
`And<Not<A>, Not<B>>`.

**Example** (Asserting that both conditions fail)

```ts doctest
import type { Nor } from "@resq-systems/types/logic";

const neither: Nor<false, false> = true;
const oneHolds: Nor<true, false> = false;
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

## Since

0.2.0
