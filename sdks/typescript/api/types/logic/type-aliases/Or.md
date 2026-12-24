# Type Alias: Or\<A, B\>

> **Or**\<`A`, `B`\> = [`If`](./If)\<`A`, `true`, [`If`](./If)\<`B`, `true`, `false`\>\>

Defined in: [packages/types/src/logic.ts:261](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L261)

Logical disjunction — `true` when either operand is exactly `true`.

**When to use**

Use to accept either of two conditions, most often to widen a probe ("a string
literal *or* a numeric literal").

**Details**

Normalizes its operands the same way [And](./And) does, so an un-narrowed
`boolean` operand yields a definite answer instead of leaking back out.

**Example** (Accepting either condition)

```ts doctest
import type { Or } from "@resq-systems/types/logic";

const either: Or<false, true> = true;
const neither: Or<false, false> = false;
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
 - [AnyTrue](./AnyTrue)

## Since

0.2.0
