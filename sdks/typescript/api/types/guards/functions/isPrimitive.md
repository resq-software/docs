# Function: isPrimitive()

> **isPrimitive**(`value`): value is string \| number \| bigint \| boolean \| symbol \| null \| undefined

Defined in: [packages/types/src/guards.ts:592](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L592)

Narrow `unknown` to any primitive — the base case of every deep walk.

**When to use**

Use as the "stop here" test of a recursive traversal: the runtime companion to
`DeepPartial`, `DeepReadonly`, and `DeepMutable`.

**Details**

Exactly the complement of [isObjectLike](./isObjectLike): every value satisfies precisely
one of the two. Functions are therefore **not** primitives.

**Example** (Collecting the leaves of an object graph)

```ts doctest
import { isPrimitive } from "@resq-systems/types/guards";

const leaves: unknown[] = [];
const walk = (node: unknown): void => {
	if (isPrimitive(node)) {
		leaves.push(node);
		return;
	}
	for (const child of Object.values(node as Record<string, unknown>)) walk(child);
};

walk({ a: 1, b: { c: "x" } });

leaves; // => [1, "x"]
```

## Parameters

### value

`unknown`

The value to test.

## Returns

value is string \| number \| bigint \| boolean \| symbol \| null \| undefined

`true` when `value` is neither an object nor a function.

## See

[isObjectLike](./isObjectLike)

## Since

0.2.0
