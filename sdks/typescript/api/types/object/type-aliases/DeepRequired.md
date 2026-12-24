# Type Alias: DeepRequired\<T\>

> **DeepRequired**\<`T`\> = `T` *extends* (...`args`) =&gt; `unknown` ? `T` : `T` *extends* `ReadonlyArray`\<infer U\> ? `ReadonlyArray`\<`DeepRequired`\<`U`\>\> : `T` *extends* `object` ? `{ [K in keyof T]-?: DeepRequired<T[K]> }` : `T`

Defined in: [packages/types/src/object.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L98)

Recursively make every property required (strip `?`). The dual of [DeepPartial](./DeepPartial).

## Type Parameters

### T

`T`
