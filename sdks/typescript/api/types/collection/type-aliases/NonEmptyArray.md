# Type Alias: NonEmptyArray\<T\>

> **NonEmptyArray**\<`T`\> = \[`T`, `...T[]`\]

Defined in: [packages/types/src/collection.ts:140](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L140)

An array guaranteed to hold at least one element. Assigning `[]` to a
`NonEmptyArray<T>` is a compile error — handy for "you must supply at least
one target / recipient / allowed origin" APIs.

## Type Parameters

### T

`T`
