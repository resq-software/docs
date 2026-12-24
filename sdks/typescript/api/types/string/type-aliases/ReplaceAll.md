# Type Alias: ReplaceAll\<S, From, To\>

> **ReplaceAll**\<`S`, `From`, `To`\> = `From` *extends* `""` ? `S` : `S` *extends* `` `${infer H}${From}${infer T}` `` ? `` `${H}${To}${ReplaceAll<T, From, To>}` `` : `S`

Defined in: [packages/types/src/string.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L90)

Replace **every** occurrence of `From` with `To` in `S`, returning `S`
unchanged when `From` does not occur. An empty `From` is a no-op (returns `S`),
so the recursion always terminates.

## Type Parameters

### S

`S` *extends* `string`

### From

`From` *extends* `string`

### To

`To` *extends* `string`
