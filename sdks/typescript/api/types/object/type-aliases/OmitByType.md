# Type Alias: OmitByType\<T, V\>

> **OmitByType**\<`T`, `V`\> = `{ [K in keyof T as T[K] extends V ? never : K]: T[K] }`

Defined in: [packages/types/src/object.ts:137](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L137)

Drop the properties of `T` whose value type is assignable to `V`.

## Type Parameters

### T

`T`

### V

`V`
