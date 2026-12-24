# Type Alias: RemoveIndexSignature\<T\>

> **RemoveIndexSignature**\<`T`\> = `{ [K in keyof T as string extends K ? never : number extends K ? never : symbol extends K ? never : K]: T[K] }`

Defined in: [packages/types/src/object.ts:153](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L153)

Strip index signatures (`[k: string]` / `[k: number]`), keeping only the
explicitly-declared keys. Useful for turning a loose record back into a
closed shape before deriving a `keyof` union from it.

## Type Parameters

### T

`T`
