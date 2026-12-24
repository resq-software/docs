# Function: isNumericString()

> **isNumericString**(`value`): `` value is `${number}` ``

Defined in: [packages/types/src/guards.ts:886](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L886)

Narrow `unknown` to the template-literal type `` `${number}` `` — a string
that really does spell a decimal number.

**When to use**

Use on strings that arrive from `process.env`, a query string, a path segment,
or a form body, before handing them to `Number` or to `string.ts#ParseInt`.

**Details**

The narrowed type is what makes `string.ts#ParseInt` sound: given a plain
`string` it can only answer `number`, but given `` `${number}` `` it resolves
the literal. The implementation is a strict decimal pattern rather than
`!Number.isNaN(Number(value))`, because that test accepts `""` (which coerces
to `0`), all-whitespace, `"0x10"`, and `"Infinity"` — none of which a caller
expecting a numeric string is prepared for.

**Example** (Strictly decimal)

```ts doctest
import { isNumericString } from "@resq-systems/types/guards";

isNumericString("42"); // => true
isNumericString("-1.5e3"); // => true
isNumericString(""); // => false
isNumericString("0x10"); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`` value is `${number}` ``

`true` when `value` is a string matching a signed decimal literal.

## See

[isFiniteNumber](./isFiniteNumber)

## Since

0.2.0
