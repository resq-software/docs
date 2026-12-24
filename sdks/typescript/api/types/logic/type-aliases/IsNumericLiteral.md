# Type Alias: IsNumericLiteral\<N\>

> **IsNumericLiteral**\<`N`\> = [`If`](./If)\<[`IsAny`](../../testing/type-aliases/IsAny)\<`N`\>, `false`, [`Or`](./Or)\<`NarrowerThan`\<`N`, `number`\>, `NarrowerThan`\<`N`, `bigint`\>\>\>

Defined in: [packages/types/src/logic.ts:814](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L814)

`true` when `N` is a numeric literal type — covering both `number` and `bigint`
literals.

**When to use**

Use when constraining an array index, a tuple length, or a fixed-precision
scale, where a widened `number` must be rejected.

**Details**

Covers `bigint` as well as `number`, matching the domain the ecosystem
expects — which is why it is not named `IsNumberLiteral`. Exported on its own
and not merely folded into [IsLiteral](./IsLiteral) because callers regularly need
exactly this question answered.

**Example** (Rejecting a widened number)

```ts doctest
import type { IsNumericLiteral } from "@resq-systems/types/logic";

const literal: IsNumericLiteral<1> = true;
const bigLiteral: IsNumericLiteral<1n> = true;
const widened: IsNumericLiteral<number> = false;
```

## Type Parameters

### N

`N`

The type to interrogate.

## See

 - [IsLiteral](./IsLiteral)
 - [IsStringLiteral](./IsStringLiteral)

## Since

0.2.0
