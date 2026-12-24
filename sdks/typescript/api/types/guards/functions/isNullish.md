# Function: isNullish()

> **isNullish**\<`A`\>(`value`): value is A & (null \| undefined)

Defined in: [packages/types/src/guards.ts:634](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L634)

Narrow a value of any type to its `null | undefined` part.

**When to use**

Use as an early return at the top of a function — `if (isNullish(x)) return …` —
when you want the rest of the body to keep everything it knew about `x`.

**Details**

Generic on purpose. A non-generic `value is null | undefined` would narrow the
*true* branch correctly and throw away everything you knew in the `else`
branch; keeping `A` means the negative branch stays
`Exclude<A, null | undefined>` rather than collapsing to `unknown`.

**Example** (The else branch keeps the useful half)

```ts doctest
import { isNullish } from "@resq-systems/types/guards";

const trimmed = (maybe: string | null): string => (isNullish(maybe) ? "" : maybe.trim());

trimmed("  hi  "); // => "hi"
trimmed(null); // => ""
```

## Type Parameters

### A

`A`

The input type, preserved through the narrowing.

## Parameters

### value

`A`

The value to test.

## Returns

value is A & (null \| undefined)

`true` when `value` is `null` or `undefined`.

## See

[isNonNullish](./isNonNullish)

## Since

0.2.0
