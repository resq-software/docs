# Type Alias: Join\<T, D\>

> **Join**\<`T`, `D`\> = `T` *extends* readonly \[infer Head, `...(infer Rest extends string[])`\] ? `Rest` *extends* readonly \[\] ? `Head` : `` `${Head}${D}${Join<Rest, D>}` `` : `""`

Defined in: [packages/types/src/string.ts:57](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/string.ts#L57)

Join a tuple of string literals with a delimiter —
`Join<["a", "b", "c"], ".">` is `"a.b.c"`. The empty tuple joins to the empty
string, and a single-element tuple joins to that element with no delimiter.

## Type Parameters

### T

`T` *extends* readonly `string`[]

### D

`D` *extends* `string`
