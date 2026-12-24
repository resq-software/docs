# Type Alias: UnionToIntersection\<U\>

> **UnionToIntersection**\<`U`\> = `U` *extends* `unknown` ? (`k`) =&gt; `void` : `never` *extends* (`k`) =&gt; `void` ? `I` : `never`

Defined in: [packages/types/src/collection.ts:90](https://github.com/resq-software/npm/blob/@resq-systems/types@0.2.1/packages/types/src/collection.ts#L90)

Convert a union into the intersection of its members —
`UnionToIntersection<{ a: 1 } | { b: 2 }>` is `{ a: 1 } & { b: 2 }`. Built on
the contravariant-parameter inference trick; the foundational primitive for
most union manipulation.

## Type Parameters

### U

`U`
