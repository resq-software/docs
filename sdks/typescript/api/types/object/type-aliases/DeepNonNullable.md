# Type Alias: DeepNonNullable\<T\>

> **DeepNonNullable**\<`T`\> = `T` *extends* (...`args`) =&gt; `unknown` ? `T` : `T` *extends* `object` ? `{ [K in keyof T]: DeepNonNullable<NonNullable<T[K]>> }` : `NonNullable`\<`T`\>

Defined in: [packages/types/src/object.ts:142](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L142)

Recursively remove `null` and `undefined` from every property.

## Type Parameters

### T

`T`
