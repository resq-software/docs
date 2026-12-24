# Type Alias: TrimRight\<S\>

> **TrimRight**\<`S`\> = `S` *extends* `` `${infer R}${Whitespace}` `` ? `TrimRight`\<`R`\> : `S`

Defined in: [packages/types/src/string.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L37)

Remove trailing whitespace from a string literal type.

## Type Parameters

### S

`S` *extends* `string`
