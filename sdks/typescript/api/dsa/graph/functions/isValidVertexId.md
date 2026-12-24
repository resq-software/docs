# Function: isValidVertexId()

> **isValidVertexId**(`id`): `id is string & Brand<"VertexId">`

Defined in: [graph.ts:821](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L821)

Type guard that validates a vertex id with Effect Schema and narrows it to
the branded [VertexId](../../schemas/type-aliases/VertexId) type.

## Parameters

### id

`unknown`

The value to check.

## Returns

`id is string & Brand<"VertexId">`

`true` if `id` is a valid vertex id.
