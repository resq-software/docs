# Type Alias: IsLiteral\<T\>

> **IsLiteral**\<`T`\> = [`Or`](./Or)\<[`IsStringLiteral`](./IsStringLiteral)\<`T`\>, [`Or`](./Or)\<[`IsNumericLiteral`](./IsNumericLiteral)\<`T`\>, [`IsBooleanLiteral`](./IsBooleanLiteral)\<`T`\>\>\>

Defined in: [packages/types/src/logic.ts:889](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/logic.ts#L889)

`true` when `T` is any primitive literal — string, numeric, or boolean.

**When to use**

Use for the composed question people actually ask: "did the caller pass a
literal, or did inference widen it to a bare primitive?" Reach for the three
specific probes when only one domain is in play.

**Details**

A disjunction of [IsStringLiteral](./IsStringLiteral), [IsNumericLiteral](./IsNumericLiteral), and
[IsBooleanLiteral](./IsBooleanLiteral), so it inherits each one's treatment of `any`,
`never`, and template patterns. Object and array types are `false`: "literal"
here means a primitive literal, not an object literal.

**Example** (Detecting a widened inference)

```ts doctest
import type { IsLiteral } from "@resq-systems/types/logic";

const stringLiteral: IsLiteral<"a"> = true;
const numberLiteral: IsLiteral<42> = true;
const booleanLiteral: IsLiteral<true> = true;
const widened: IsLiteral<string> = false;
```

## Type Parameters

### T

`T`

The type to interrogate.

## See

 - [IsStringLiteral](./IsStringLiteral)
 - [IsNumericLiteral](./IsNumericLiteral)
 - [IsBooleanLiteral](./IsBooleanLiteral)

## Since

0.2.0
