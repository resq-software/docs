# Type Alias: Head\<T\>

> **Head**\<`T`\> = `T` *extends* readonly \[infer H, `...unknown[]`\] ? `H` : `never`

Defined in: [packages/types/src/collection.ts:32](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L32)

The first element of a tuple, or `never` for the empty tuple.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
