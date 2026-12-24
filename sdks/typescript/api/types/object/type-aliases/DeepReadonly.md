# Type Alias: DeepReadonly\<T\>

> **DeepReadonly**\<`T`\> = `T` *extends* (...`args`) =&gt; `unknown` ? `T` : `T` *extends* `ReadonlyMap`\<infer K, infer V\> ? `ReadonlyMap`\<`DeepReadonly`\<`K`\>, `DeepReadonly`\<`V`\>\> : `T` *extends* `ReadonlySet`\<infer U\> ? `ReadonlySet`\<`DeepReadonly`\<`U`\>\> : `T` *extends* `ReadonlyArray`\<infer U\> ? `ReadonlyArray`\<`DeepReadonly`\<`U`\>\> : `T` *extends* `object` ? `{ readonly [K in keyof T]: DeepReadonly<T[K]> }` : `T`

Defined in: [packages/types/src/object.ts:63](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L63)

Recursively mark every property (and array element, map/set member)
`readonly`. Functions are left intact. Ideal for `as const`-style frozen
configuration and immutable snapshots.

## Type Parameters

### T

`T`
