# Variable: GraphOptionsSchema

> `const` **GraphOptionsSchema**: `Struct`\<\{ `directed`: `optional`\<`Boolean`\>; \}\>

Defined in: [schemas.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L126)

Construction options for Graph. The schema leaves `directed`
optional (no schema-level default); Graph itself treats an omitted
value as `true` (directed).
