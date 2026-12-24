# Type Alias: Mutable\<T\>

> **Mutable**\<`T`\> = `{ -readonly [K in keyof T]: T[K] }`

Defined in: [packages/types/src/object.ts:35](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L35)

Non-recursively strip `readonly` from every property. The dual of the
built-in `Readonly`.

## Type Parameters

### T

`T`
