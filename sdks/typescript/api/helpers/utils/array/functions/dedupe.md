# Function: dedupe()

> **dedupe**\<`T`\>(`input`, `equals?`): `T`[]

Defined in: [packages/helpers/src/utils/array.ts:102](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/array.ts#L102)

Remove duplicate items from an array.

Creates a new array with duplicate items removed. Uses strict equality by default,
or a custom equality function if provided. Order of first occurrence is preserved.

Comparison is pairwise against every item already kept, so runtime is O(n²);
for large arrays with cheap identity semantics prefer a `Set`. `equals` is
invoked as `equals(candidate, kept)`.

`equals` is typed as an `Equivalence<T>` — structurally just
`(self: T, that: T) => boolean`, so any existing callback still fits — which
makes the instances and combinators in `@resq-systems/types/equivalence`
directly usable here: `dedupe(xs, eqSameValue())`,
`dedupe(xs, structOf({ id: eqString }))`, `dedupe(xs, mapInput(eqString, f))`.
Note that the default is `===` rather than `eqSameValue()`, so `NaN` values
are **not** deduped unless you pass an equivalence that handles them.

## Type Parameters

### T

`T`

## Parameters

### input

`T`[]

The array to deduplicate

### equals?

`Equivalence`\<`T`\>

Optional custom equality function to compare items (defaults to strict equality)

## Returns

`T`[]

A new array with duplicate items removed

## Example

```ts
dedupe([1, 2, 2, 3, 1]) // [1, 2, 3]
dedupe(['a', 'b', 'a', 'c']) // ['a', 'b', 'c']

// With custom equality function
const objects = [{id: 1}, {id: 2}, {id: 1}]
dedupe(objects, (a, b) => a.id === b.id) // [{id: 1}, {id: 2}]
```

## See

[\`@resq-systems/types/equivalence\`](https://www.npmjs.com/package/@resq-systems/types)
  for `Equivalence`, its lawful instances, and the `combine` / `mapInput` /
  `structOf` combinators over them.
