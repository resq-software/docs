# Function: validateSafe()

> **validateSafe**\<`T`\>(`schema`, `input`): `ValidationResult`\<`T`\[`"Type"`\]\>

Defined in: [schemas.ts:200](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/schemas.ts#L200)

Decode `input` against `schema` and return a discriminated result
instead of throwing. Mirrors the `Result<T, E>` shape used
elsewhere in `@resq-systems/helpers`.

## Type Parameters

### T

`T` *extends* `AnySchema`

## Parameters

### schema

`T`

### input

`unknown`

## Returns

`ValidationResult`\<`T`\[`"Type"`\]\>

`{ success: true, data }` on success; `{ success: false,
  error &#125;` (with the parse-error message) on failure.

## Example

```ts
const r = validateSafe(GraphEdgeSchema, body);
if (!r.success) return new Response(r.error, { status: 400 });
graph.addEdge(r.data.source, r.data.target, r.data.weight);
```
