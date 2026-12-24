# Function: areArraysShallowEqual()

> **areArraysShallowEqual**\<`T`\>(`arr1`, `arr2`): `boolean`

Defined in: [packages/helpers/src/utils/array.ts:316](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/array.ts#L316)

**`Internal`**

Check if two arrays are shallow equal.

Compares two arrays for shallow equality by checking if they have the same length
and the same elements at each index using Object.is comparison. Returns true if arrays are
the same reference, have different lengths, or any elements differ.

## Type Parameters

### T

`T`

## Parameters

### arr1

readonly `T`[]

First array to compare

### arr2

readonly `T`[]

Second array to compare

## Returns

`boolean`

True if arrays are shallow equal, false otherwise

## Example

```ts
areArraysShallowEqual([1, 2, 3], [1, 2, 3]) // true
areArraysShallowEqual([1, 2, 3], [1, 2, 4]) // false
areArraysShallowEqual(['a', 'b'], ['a', 'b']) // true
areArraysShallowEqual([1, 2], [1, 2, 3]) // false

const obj = {x: 1}
areArraysShallowEqual([obj], [obj]) // true (same reference)
areArraysShallowEqual([{x: 1}], [{x: 1}]) // false (different objects)
```

## See

[\`@resq-systems/types/equivalence\`](https://www.npmjs.com/package/@resq-systems/types)
  — this function is exactly `arrayOf(eqSameValue())` from that module, with a
  reference-identity fast path in front. Because it compares with `Object.is`
  rather than `===`, `eqSameValue` (not `eqStrict`) is its element relation:
  `NaN` elements compare equal and `0` / `-0` compare unequal. Kept here as a
  plain `export function` so the emitted declaration form does not change; a
  future consolidation onto `arrayOf(eqSameValue())` is mechanical.
