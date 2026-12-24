# Type Alias: UnionToTuple\<U\>

> **UnionToTuple**\<`U`\> = [`LastInUnion`](./LastInUnion)\<`U`\> *extends* infer L ? \[`U`\] *extends* \[`never`\] ? \[\] : \[`...UnionToTuple<Exclude<U, L>>`, `L`\] : `never`

Defined in: [packages/types/src/collection.ts:124](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L124)

Convert a union into a tuple of its members. Order follows the compiler's
internal union ordering, so treat the *set* of elements as meaningful and the
order as incidental. Useful for iterating a union at the type level.

`UnionToTuple<"a" | "b">` is `["a", "b"]` (or `["b", "a"]`, version-dependent).

## Type Parameters

### U

`U`
