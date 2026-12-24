# Function: addValidatedEdge()

> **addValidatedEdge**(`graph`, `source`, `target`, `weight?`): `boolean`

Defined in: [graph.ts:802](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L802)

Validates an edge with Effect Schema before adding it to a string-keyed
graph, so malformed input is rejected instead of silently corrupting it.

## Parameters

### graph

[`Graph`](../classes/Graph)\<`string`\>

The target graph.

### source

`string`

Source vertex id.

### target

`string`

Target vertex id.

### weight?

`number` = `1`

Edge weight. Defaults to `1`.

## Returns

`boolean`

`true` if the edge passed validation and was added.
