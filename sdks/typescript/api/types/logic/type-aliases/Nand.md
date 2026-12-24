# Type Alias: Nand\<A, B\>

> **Nand**\<`A`, `B`\> = [`Not`](./Not)\<[`And`](./And)\<`A`, `B`\>\>

Defined in: [packages/types/src/logic.ts:326](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L326)

Negated conjunction — `true` unless **both** operands are `true`.

**When to use**

Use when a generic constraint needs to express "not both of these" without
nesting a [Not](./Not) around an [And](./And) at every use site.

**Details**

`Nand<A, B>` is exactly `Not<And<A, B>>`, and De Morgan's law holds over the
normalized operators: it equals `Or<Not<A>, Not<B>>`.

**Example** (Forbidding the both-true case)

```ts doctest
import type { Nand } from "@resq-systems/types/logic";

const bothTrue: Nand<true, true> = false;
const notBoth: Nand<true, false> = true;
```

## Type Parameters

### A

`A` *extends* `boolean`

Left operand.

### B

`B` *extends* `boolean`

Right operand.

## See

 - [And](./And)
 - [Nor](./Nor)

## Since

0.2.0
