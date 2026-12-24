# Type Alias: Reverse\<T\>

> **Reverse**\<`T`\> = `T` *extends* readonly \[infer H, `...(infer R)`\] ? \[`...Reverse<R>`, `H`\] : \[\]

Defined in: [packages/types/src/collection.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L57)

Reverse a tuple's element order.

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
