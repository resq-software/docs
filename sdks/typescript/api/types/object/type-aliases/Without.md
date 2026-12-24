# Type Alias: Without\<T, U\>

> **Without**\<`T`, `U`\> = `{ [K in Exclude<keyof T, keyof U>]?: never }`

Defined in: [packages/types/src/object.ts:168](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L168)

The keys of `T` that are absent from `U`, each typed `never` — the helper
behind [XOR](./XOR). Present only so the "forbidden" keys of one branch are
explicitly excluded in the other.

## Type Parameters

### T

`T`

### U

`U`
