# Function: areObjectsShallowEqual()

> **areObjectsShallowEqual**\<`T`\>(`obj1`, `obj2`): `boolean`

Defined in: [packages/helpers/src/utils/object.ts:297](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/object.ts#L297)

**`Internal`**

Performs a shallow equality check between two objects. Compares all enumerable own properties
using Object.is for value comparison. Returns true if both objects have the same keys and values.

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### obj1

`T`

First object to compare

### obj2

`T`

Second object to compare

## Returns

`boolean`

True if objects are shallow equal, false otherwise

## Example

```ts
const a = { x: 1, y: 2 }
const b = { x: 1, y: 2 }
const c = { x: 1, y: 3 }
areObjectsShallowEqual(a, b) // true
areObjectsShallowEqual(a, c) // false
areObjectsShallowEqual(a, a) // true (same reference)
```

## See

[\`@resq-systems/types/equivalence\`](https://www.npmjs.com/package/@resq-systems/types)
  — this is an `Equivalence<T>` instance, not a function that takes one. Its
  per-key relation is `Object.is`, which is `eqSameValue()` in that module's
  vocabulary and the reason it ships `eqSameValue` alongside `eqStrict`:
  `NaN` values compare equal and `0` / `-0` compare unequal. The key set it
  compares is the own **enumerable** keys, exactly what `Object.keys` returns,
  so a non-enumerable own property is invisible to both operands and the
  relation stays symmetric. `structOf` is the typed counterpart when the key
  set is known ahead of time; `recordOf` when it is not. Kept here as a plain
  `export function` so the emitted declaration form does not change.
