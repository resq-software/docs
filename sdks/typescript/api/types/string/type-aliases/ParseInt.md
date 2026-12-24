# Type Alias: ParseInt\<S\>

> **ParseInt**\<`S`\> = `S` *extends* `` `${infer N extends number}` `` ? `N` : `never`

Defined in: [packages/types/src/string.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L108)

Parse a numeric string literal into a `number` literal type —
`ParseInt<"42">` is `42`. Resolves to `never` for non-numeric strings.

## Type Parameters

### S

`S` *extends* `string`
