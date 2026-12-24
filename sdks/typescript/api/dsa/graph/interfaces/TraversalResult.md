# Interface: TraversalResult\<T\>

Defined in: [graph.ts:92](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L92)

Result of a graph traversal (BFS or DFS).

All three collections cover exactly the vertices reachable from the start,
and are empty when the start vertex is not in the graph.

## Type Parameters

### T

`T`

## Properties

### distances

> **distances**: `Map`\<`T`, `number`\>

Defined in: [graph.ts:104](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L104)

Maps each visited vertex to its distance from the start: hop count for
[Graph.bfs](../classes/Graph#bfs), recursion depth for [Graph.dfs](../classes/Graph#dfs).

***

### parents

> **parents**: `Map`\<`T`, `T` \| `null`\>

Defined in: [graph.ts:99](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L99)

Maps each visited vertex to the vertex it was reached from; the start
vertex maps to `null`. Follow it back to reconstruct a path.

***

### vertices

> **vertices**: `T`[]

Defined in: [graph.ts:94](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L94)

Reachable vertices in the order they were visited.
