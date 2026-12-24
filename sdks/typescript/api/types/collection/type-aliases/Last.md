# Type Alias: Last\<T\>

> **Last**\<`T`\> = `T` *extends* readonly \[`...unknown[]`, infer L\] ? `L` : `never`

Defined in: [packages/types/src/collection.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L40)

The last element of a tuple, or `never` for the empty tuple.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
