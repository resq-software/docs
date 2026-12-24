# Type Alias: Flatten\<T\>

> **Flatten**\<`T`\> = `T` *extends* readonly \[infer First, `...(infer Rest extends readonly unknown[][])`\] ? \[`...First`, `...Flatten<Rest>`\] : \[\]

Defined in: [packages/types/src/collection.ts:149](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L149)

Flatten a tuple of tuples by one level —
`Flatten<[[1, 2], [3]]>` is `[1, 2, 3]`.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
