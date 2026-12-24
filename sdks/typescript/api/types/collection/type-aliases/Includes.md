# Type Alias: Includes\<T, E\>

> **Includes**\<`T`, `E`\> = `T` *extends* readonly \[infer H, `...(infer R)`\] ? \[`E`\] *extends* \[`H`\] ? \[`H`\] *extends* \[`E`\] ? `true` : `Includes`\<`R`, `E`\> : `Includes`\<`R`, `E`\> : `false`

Defined in: [packages/types/src/collection.ts:72](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L72)

Whether `T` includes the element `E` (structural equality).

## Type Parameters

### T

`T` *extends* readonly `unknown`[]

### E

`E`
