# Type Alias: TupleToUnion\<T\>

> **TupleToUnion**\<`T`\> = `T`\[`number`\]

Defined in: [packages/types/src/collection.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L66)

Collapse a tuple into the union of its element types —
`TupleToUnion<["a", "b"]>` is `"a" | "b"`. The idiomatic way to turn a
`readonly [...] as const` allow-list into a validating literal union.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
