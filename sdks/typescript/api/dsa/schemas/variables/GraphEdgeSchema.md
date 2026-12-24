# Variable: GraphEdgeSchema

> `const` **GraphEdgeSchema**: `Struct`\<\{ `source`: `String`; `target`: `String`; `weight`: `optional`\<`Finite`\>; \}\>

Defined in: [schemas.ts:136](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L136)

Schema for an edge in a Graph: non-empty source and target,
optional finite numeric weight (NaN/Infinity rejected).
