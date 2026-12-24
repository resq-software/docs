# Variable: VertexIdSchema

> `const` **VertexIdSchema**: `brand`\<`String`, `"VertexId"`\>

Defined in: [schemas.ts:150](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L150)

Schema for a graph vertex identifier: a non-empty string carrying a
nominal `VertexId` brand. A `VertexId` is assignable to `string`, but a
plain `string` is not assignable to `VertexId` without going through
validation — see isValidVertexId.
