# Function: isNonEmptyArray()

> **isNonEmptyArray**\<`T`\>(`value`): `value is ReadonlyNonEmptyArray<T>`

Defined in: [packages/types/src/guards.ts:1105](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1105)

Narrow an array to a [ReadonlyNonEmptyArray](../../collection/type-aliases/ReadonlyNonEmptyArray).

**When to use**

Use before reading `xs[0]` under `noUncheckedIndexedAccess` — every `xs[0]!` you
have ever written is an unchecked assertion this guard replaces with a checked
one.

**Details**

After this guard, `xs[0]` is `T` rather than `T | undefined`.

Takes an array rather than `unknown` on purpose: this asks "is it empty", not
"is it an array". Compose with [isArray](./isArray) when the input is unknown.

**Example** (Index access without an assertion)

```ts doctest
import { isNonEmptyArray } from "@resq-systems/types/guards";

const first = (xs: readonly string[]): string => {
	if (!isNonEmptyArray(xs)) throw new Error("expected at least one");
	return xs[0];
};

first(["a", "b"]); // => "a"
```

## Type Parameters

### T

`T`

The element type.

## Parameters

### value

readonly `T`[]

The array to test.

## Returns

`value is ReadonlyNonEmptyArray<T>`

`true` when `value` has at least one element.

## See

[isArray](./isArray)

## Since

0.2.0
