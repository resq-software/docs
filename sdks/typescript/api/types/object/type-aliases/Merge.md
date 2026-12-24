# Type Alias: Merge\<T, U\>

> **Merge**\<`T`, `U`\> = [`Simplify`](./Simplify)\<`Omit`\<`T`, keyof `U`\> & `U`\>

Defined in: [packages/types/src/object.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L129)

Shallow-merge `U` onto `T`: keys in both come from `U`, the result is
flattened. `Merge<{ a: 1; b: 2 }, { b: 3; c: 4 }>` is `{ a: 1; b: 3; c: 4 }`.

## Type Parameters

### T

`T`

### U

`U`
