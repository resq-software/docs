# Interface: Vertex\<T, M\>

Defined in: [graph.ts:60](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L60)

Vertex with adjacency list.

## Type Parameters

### T

`T`

Type of vertex identifiers.

### M

`M` = `Record`\<`string`, `unknown`\>

Shape of the optional structured metadata (see [Edge](./Edge)).

## Properties

### edges

> **edges**: [`Edge`](./Edge)\<`T`, `M`\>[]

Defined in: [graph.ts:64](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L64)

Outgoing edges

***

### metadata?

> `optional` **metadata?**: `M`

Defined in: [graph.ts:66](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L66)

Optional vertex metadata, typed as `M`.

***

### value

> **value**: `T`

Defined in: [graph.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L62)

Vertex value/id
