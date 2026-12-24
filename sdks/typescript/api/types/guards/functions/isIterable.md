# Function: isIterable()

> **isIterable**(`value`): `value is Iterable<unknown, any, any>`

Defined in: [packages/types/src/guards.ts:1187](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1187)

Narrow `unknown` to `Iterable<unknown>` — the precondition for `for…of`,
spread, and array destructuring.

**When to use**

Use before spreading or iterating a value you did not construct, to turn a
`TypeError: x is not iterable` into a branch you chose.

**Details**

Checks for a callable `Symbol.iterator`, which is what the language itself
checks. Strings pass (they are iterable); plain objects do not.

**Example** (Normalizing one-or-many)

```ts doctest
import { isIterable } from "@resq-systems/types/guards";

const toArray = (input: unknown): unknown[] => (isIterable(input) ? [...input] : [input]);

toArray(new Set([1, 2])); // => [1, 2]
toArray(7); // => [7]
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is Iterable<unknown, any, any>`

`true` when `value` exposes a callable `Symbol.iterator`.

## See

 - [isAsyncIterable](./isAsyncIterable)
 - [isArrayLike](./isArrayLike)

## Since

0.2.0
