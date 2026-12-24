# Type Alias: TrimLeft\<S\>

> **TrimLeft**\<`S`\> = `S` *extends* `` `${Whitespace}${infer R}` `` ? `TrimLeft`\<`R`\> : `S`

Defined in: [packages/types/src/string.ts:34](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L34)

Remove leading whitespace from a string literal type.

## Type Parameters

### S

`S` *extends* `string`
