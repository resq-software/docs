# Type Alias: Tail\<T\>

> **Tail**\<`T`\> = `T` *extends* readonly \[`unknown`, `...(infer R)`\] ? `R` : \[\]

Defined in: [packages/types/src/collection.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L37)

Everything after the first element of a tuple (the empty tuple if `T` is empty).

## Type Parameters

### T

`T` *extends* readonly `unknown`[]
