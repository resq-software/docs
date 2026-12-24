# Function: createValidator()

> **createValidator**\<`T`\>(`schema`): (`input`) =&gt; `T`\[`"Type"`\]

Defined in: [schemas.ts:229](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L229)

Build a reusable, throwing decoder bound to one schema. Equivalent
to currying [validate](./validate).

The returned function decodes its input synchronously and **throws** the
Effect parse error on invalid input, exactly like [validate](./validate). Reach for
[validateSafe](./validateSafe) when you want a non-throwing result instead.

## Type Parameters

### T

`T` *extends* `AnySchema`

## Parameters

### schema

`T`

## Returns

A decoder that maps trusted input to `T["Type"]`, throwing on a
  parse failure.

(`input`) =&gt; `T`\[`"Type"`\]

## Example

```ts
const parseEdge = createValidator(GraphEdgeSchema);
const edge = parseEdge(rawJson);
```
