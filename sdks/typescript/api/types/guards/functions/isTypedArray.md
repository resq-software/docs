# Function: isTypedArray()

> **isTypedArray**(`value`): `value is ArrayBufferView<ArrayBufferLike>`

Defined in: [packages/types/src/guards.ts:1778](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/guards.ts#L1778)

Narrow `unknown` to a typed array — one of the twelve `%TypedArray%` kinds,
**excluding** `DataView`.

**When to use**

Use when the branch is going to treat the value as an indexed, iterable,
`length`-bearing sequence of numbers — which a `DataView` is not.

**Details**

This is what `node:util.types.isTypedArray` and lodash's `isTypedArray` mean by
the name, and matching them is the point: these guards get swapped for one
another. `DataView` is the sole `ArrayBufferView` that is not a typed array —
it has no `length`, no element type, and is not iterable — so a single tag
comparison separates it out. Use [isArrayBufferView](./isArrayBufferView) when you genuinely
want both.

**Example** (The one `ArrayBufferView` that is excluded)

```ts doctest
import { isTypedArray } from "@resq-systems/types/guards";

isTypedArray(new Uint8Array(1)); // => true
isTypedArray(new DataView(new ArrayBuffer(8))); // => false
isTypedArray(new ArrayBuffer(8)); // => false
```

## Parameters

### value

`unknown`

The value to test.

## Returns

`value is ArrayBufferView<ArrayBufferLike>`

`true` when `value` is a typed array from any realm.

## See

 - [isArrayBufferView](./isArrayBufferView)
 - [isUint8Array](./isUint8Array)

## Since

0.2.0
