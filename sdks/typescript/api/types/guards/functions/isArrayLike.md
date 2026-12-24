# Function: isArrayLike()

> **isArrayLike**(`value`): `value is ArrayLike<unknown>`

Defined in: [packages/types/src/guards.ts:1144](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1144)

Narrow `unknown` to `ArrayLike<unknown>` — indexable, with a sane `length`.

**When to use**

Use when you want everything `Array.from` accepts but `Array.isArray` rejects:
DOM `NodeList` and `HTMLCollection`, the `arguments` object, typed arrays, and
strings.

**Details**

Functions are excluded even though they have a `length`, because theirs counts
declared parameters and indexing one yields nothing.

**Example** (Indexing anything array-shaped)

```ts doctest
import { isArrayLike } from "@resq-systems/types/guards";

const collect = (input: unknown): unknown[] => {
	if (!isArrayLike(input)) return [];
	const out: unknown[] = [];
	for (let i = 0; i < input.length; i += 1) out.push(input[i]);
	return out;
};

collect("abc"); // => ["a", "b", "c"]
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is ArrayLike<unknown>`

`true` when `value` is a string, or an object with a valid `length`.

## See

 - [isArray](./isArray)
 - [isIterable](./isIterable)

## Since

0.2.0
