# Function: isArray()

> **isArray**(`value`): `value is readonly unknown[]`

Defined in: [packages/types/src/guards.ts:1067](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1067)

Narrow `unknown` to `readonly unknown[]`.

**When to use**

Use in place of `Array.isArray` everywhere, and especially when the value being
tested is already typed `readonly T[]`.

**Details**

This wrapper exists for one concrete reason: TypeScript issue #17002. The
built-in `Array.isArray` is declared `arg is any[]`, so guarding a
`readonly T[]` with it *widens* the value to `any[]` — silently discarding both
the `readonly` modifier and the element type, inside the very branch you wrote
to make things safer. Declaring the predicate as `readonly unknown[]` fixes
both halves.

**Example** (Iterating a parsed payload)

```ts doctest
import { isArray } from "@resq-systems/types/guards";

const parsed: unknown = JSON.parse("[1,2,3]");
const seen: unknown[] = [];
if (isArray(parsed)) for (const item of parsed) seen.push(item);

seen; // => [1, 2, 3]
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is readonly unknown[]`

`true` when `value` is an array.

## See

 - [isNonEmptyArray](./isNonEmptyArray)
 - [isArrayLike](./isArrayLike)

## Since

0.2.0
