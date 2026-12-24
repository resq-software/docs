# Type Alias: Split\<S, D\>

> **Split**\<`S`, `D`\> = `S` *extends* `` `${infer Head}${D}${infer Tail}` `` ? \[`Head`, `...Split<Tail, D>`\] : \[`S`\]

Defined in: [packages/types/src/string.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L48)

Split a string literal on a delimiter into a tuple of segments —
`Split<"a.b.c", ".">` is `["a", "b", "c"]`. When the delimiter never occurs
the whole string is returned as a single-element tuple (`Split<"abc", ".">` is
`["abc"]`), so the result is never the empty tuple.

## Type Parameters

### S

`S` *extends* `string`

### D

`D` *extends* `string`
