# Type Alias: DeepMutable\<T\>

> **DeepMutable**\<`T`\> = `T` *extends* (...`args`) =&gt; `unknown` ? `T` : `T` *extends* `ReadonlyMap`\<infer K, infer V\> ? `Map`\<`DeepMutable`\<`K`\>, `DeepMutable`\<`V`\>\> : `T` *extends* `ReadonlySet`\<infer U\> ? `Set`\<`DeepMutable`\<`U`\>\> : `T` *extends* `ReadonlyArray`\<infer U\> ? `DeepMutable`\<`U`\>[] : `T` *extends* `object` ? `{ -readonly [K in keyof T]: DeepMutable<T[K]> }` : `T`

Defined in: [packages/types/src/object.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/object.ts#L76)

Recursively strip `readonly` — the dual of [DeepReadonly](./DeepReadonly).

## Type Parameters

### T

`T`
