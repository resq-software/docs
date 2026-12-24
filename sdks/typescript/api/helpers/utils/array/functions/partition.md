# Function: partition()

> **partition**\<`T`\>(`arr`, `predicate`): \[`T`[], `T`[]\]

Defined in: [packages/helpers/src/utils/array.ts:271](https://github.com/resq-software/npm/blob/@resq-systems/helpers@0.6.2/packages/helpers/src/utils/array.ts#L271)

**`Internal`**

Split an array into two arrays based on a predicate function.

Partitions an array into two arrays: one containing items that satisfy
the predicate, and another containing items that do not. The original array order is preserved.

`predicate` is typed as a `Predicate<T>` — structurally just
`(value: T) => boolean`, so any existing callback still fits — which makes
this the workspace's partition over the guard algebra in
`@resq-systems/types/predicate`: `partition(xs, allOf(isA, isB))`,
`partition(xs, not(isBlank))`, `partition(xs, someOf(rules))` all compose
without an adapter. The predicate is applied to the element only; unlike
`Array.prototype.filter` it never receives an index.

## Type Parameters

### T

`T`

## Parameters

### arr

`T`[]

The array to partition

### predicate

`Predicate`\<`T`\>

The predicate function to test each item

## Returns

\[`T`[], `T`[]\]

A tuple of two arrays: [satisfying items, non-satisfying items]

## Example

```ts
const [evens, odds] = partition([1, 2, 3, 4, 5], x => x % 2 === 0)
// evens: [2, 4], odds: [1, 3, 5]

const [adults, minors] = partition(
  [{name: 'Alice', age: 30}, {name: 'Bob', age: 17}],
  person => person.age >= 18
)
// adults: [{name: 'Alice', age: 30}], minors: [{name: 'Bob', age: 17}]
```

## See

[\`@resq-systems/types/predicate\`](https://www.npmjs.com/package/@resq-systems/types)
  for `Predicate` and the `allOf` / `anyOf` / `noneOf` / `and` / `or`
  combinators that feed it.
