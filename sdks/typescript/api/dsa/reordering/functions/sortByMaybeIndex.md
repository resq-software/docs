# Function: sortByMaybeIndex()

> **sortByMaybeIndex**\<`T`\>(`a`, `b`): `number`

Defined in: [reordering.ts:223](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/reordering.ts#L223)

Comparator ordering objects whose `index` may be missing. Items with an
index sort ascending among themselves; an item without an index (`null` or
`undefined`) always sorts *after* one that has an index. Two index-less
items compare equal.

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### a

`T`

### b

`T`

## Returns

`number`

A negative number, `0`, or a positive number per the usual
  comparator contract.
