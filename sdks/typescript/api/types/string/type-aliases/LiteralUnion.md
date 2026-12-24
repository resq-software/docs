# Type Alias: LiteralUnion\<Known\>

> **LiteralUnion**\<`Known`\> = `Known` \| `string` & `object`

Defined in: [packages/types/src/string.ts:102](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L102)

The "open literal union" idiom: a known set of string literals that still
accepts any other string, while preserving autocomplete for the known
members. `LiteralUnion<"development" | "production">` behaves like `string`
but suggests the two known values.

## Type Parameters

### Known

`Known` *extends* `string`
