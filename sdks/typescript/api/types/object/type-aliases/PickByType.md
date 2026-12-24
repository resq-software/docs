# Type Alias: PickByType\<T, V\>

> **PickByType**\<`T`, `V`\> = `{ [K in keyof T as T[K] extends V ? K : never]: T[K] }`

Defined in: [packages/types/src/object.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L132)

Keep only the properties of `T` whose value type is assignable to `V`.

## Type Parameters

### T

`T`

### V

`V`
