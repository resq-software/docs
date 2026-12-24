# Class: Graph\<T, M\>

Defined in: [graph.ts:152](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L152)

Weighted Graph with Adjacency List representation

Supports both directed and undirected graphs with weighted edges.
Implements common graph algorithms including BFS, DFS, Dijkstra's shortest
path, A* search, and topological sort.

Time Complexity:
- addVertex: O(1)
- addEdge: O(1)
- removeVertex: O(V + E)
- removeEdge: O(E)
- BFS/DFS: O(V + E)
- Dijkstra/A*: O((V + E) log V) with priority queue

Space Complexity: O(V + E)

## Example

```ts
const graph = new Graph<string>();
graph.addVertex('A').addVertex('B').addVertex('C');
graph.addEdge('A', 'B', 1);
graph.addEdge('A', 'C', 4);
const path = graph.findShortestPath('A', 'C');
```

## Type Parameters

### T

`T`

Type of vertex identifiers

### M

`M` = `Record`\<`string`, `unknown`\>

Shape of the optional structured metadata attached to
  vertices and edges. Defaults to `Record<string, unknown>` so existing
  `Graph<T>` usage keeps compiling; supply a concrete `M` (for example
  `Graph<string, { lastSeen: number }>`) to get typed reads from
  [Graph.getVertexMetadata](#getvertexmetadata) and [Graph.getNeighbors](#getneighbors).

## Constructors

### Constructor

> **new Graph**\<`T`, `M`\>(`options?`): `Graph`\<`T`, `M`\>

Defined in: [graph.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L162)

Creates a new graph.

#### Parameters

##### options?

[`GraphOptions`](../interfaces/GraphOptions) = `{}`

Configuration options.

#### Returns

`Graph`\<`T`, `M`\>

#### Throws

If options validation fails.

## Accessors

### edgeCount

#### Get Signature

> **get** **edgeCount**(): `number`

Defined in: [graph.ts:184](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L184)

Returns the total number of edges in the graph. In an undirected graph
each edge is stored twice, except a self-loop which is stored once; both
are counted as one edge, so the result is always an integer.

##### Returns

`number`

***

### vertexCount

#### Get Signature

> **get** **vertexCount**(): `number`

Defined in: [graph.ts:175](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L175)

Returns the number of vertices in the graph.

##### Returns

`number`

## Methods

### addEdge()

> **addEdge**(`source`, `target`, `weight?`, `metadata?`): `this`

Defined in: [graph.ts:245](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L245)

Adds (or updates) a weighted edge between two vertices, creating either
endpoint if it is missing. For an undirected graph the reverse edge is
added too. Re-adding an existing edge overwrites its weight and metadata.

#### Parameters

##### source

`T`

##### target

`T`

##### weight?

`number` = `1`

##### metadata?

`M`

#### Returns

`this`

This graph, for chaining.

***

### addVertex()

> **addVertex**(`vertex`, `metadata?`): `this`

Defined in: [graph.ts:219](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L219)

Adds a vertex to the graph. A no-op if the vertex already exists.

#### Parameters

##### vertex

`T`

##### metadata?

`M`

#### Returns

`this`

This graph, for chaining.

***

### addVertices()

> **addVertices**(`vertices`): `this`

Defined in: [graph.ts:231](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L231)

Adds multiple vertices at once.

#### Parameters

##### vertices

`T`[]

#### Returns

`this`

This graph, for chaining.

***

### astar()

> **astar**(`start`, `end`, `h`): \{ `cost`: `number`; `path`: `T`[]; \} \| `null`

Defined in: [graph.ts:512](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L512)

Finds the shortest path using A* search guided by a heuristic. Returns an
optimal path when `h` is admissible (never overestimates the true cost).

#### Parameters

##### start

`T`

Starting vertex.

##### end

`T`

Ending vertex.

##### h

(`a`, `b`) =&gt; `number`

Heuristic estimating the cost from a vertex to `end`.

#### Returns

\{ `cost`: `number`; `path`: `T`[]; \} \| `null`

The path and its cost, or `null` if no path exists.

***

### bfs()

> **bfs**(`start`): [`TraversalResult`](../interfaces/TraversalResult)\<`T`\>

Defined in: [graph.ts:343](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L343)

Breadth-first traversal from `start`, visiting nearer vertices first.

#### Parameters

##### start

`T`

Starting vertex.

#### Returns

[`TraversalResult`](../interfaces/TraversalResult)\<`T`\>

Traversal result with vertices, parents, and hop distances. All
  three collections are empty when `start` is not in the graph.

***

### clear()

> **clear**(): `void`

Defined in: [graph.ts:739](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L739)

Clears all vertices and edges.

#### Returns

`void`

***

### dfs()

> **dfs**(`start`): [`TraversalResult`](../interfaces/TraversalResult)\<`T`\>

Defined in: [graph.ts:387](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L387)

Depth-first traversal from `start`, following each branch to its end
before backtracking.

#### Parameters

##### start

`T`

Starting vertex.

#### Returns

[`TraversalResult`](../interfaces/TraversalResult)\<`T`\>

Traversal result with vertices, parents, and depth per vertex.
  All three collections are empty when `start` is not in the graph.

***

### findAllPaths()

> **findAllPaths**(`start`, `end`, `maxDepth?`): `T`[][]

Defined in: [graph.ts:569](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L569)

Finds every simple path between two vertices, bounded by `maxDepth` to
keep the search finite on large or cyclic graphs.

#### Parameters

##### start

`T`

Starting vertex.

##### end

`T`

Ending vertex.

##### maxDepth?

`number` = `10`

Maximum path length in edges. Defaults to `10`.

#### Returns

`T`[][]

All paths found, each an ordered list of vertices.

***

### findShortestPath()

> **findShortestPath**(`start`, `end`): [`PathResult`](../interfaces/PathResult)\<`T`\>

Defined in: [graph.ts:436](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L436)

Finds the shortest path between two vertices with Dijkstra's algorithm.
Assumes non-negative edge weights.

#### Parameters

##### start

`T`

Starting vertex.

##### end

`T`

Ending vertex.

#### Returns

[`PathResult`](../interfaces/PathResult)\<`T`\>

A path result; `found` is `false` with an empty path and
  infinite distance when no route exists.

***

### getConnectedComponents()

> **getConnectedComponents**(): `T`[][]

Defined in: [graph.ts:691](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L691)

Groups vertices into connected components. Intended for undirected
graphs; on a directed graph it treats edges as bidirectional and so
yields weakly-connected components.

#### Returns

`T`[][]

One array of vertices per component.

***

### getNeighbors()

> **getNeighbors**(`vertex`): [`Edge`](../interfaces/Edge)\<`T`, `M`\>[]

Defined in: [graph.ts:318](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L318)

Gets the outgoing edges of a vertex, or an empty array if it is unknown.

#### Parameters

##### vertex

`T`

#### Returns

[`Edge`](../interfaces/Edge)\<`T`, `M`\>[]

***

### getVertexMetadata()

> **getVertexMetadata**(`vertex`): `M` \| `undefined`

Defined in: [graph.ts:332](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L332)

Gets vertex metadata, typed as `M`.

#### Parameters

##### vertex

`T`

#### Returns

`M` \| `undefined`

***

### getVertices()

> **getVertices**(): `T`[]

Defined in: [graph.ts:325](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L325)

Gets all vertices in the graph.

#### Returns

`T`[]

***

### hasCycle()

> **hasCycle**(): `boolean`

Defined in: [graph.ts:654](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L654)

Detects whether the graph contains a cycle. Uses topological sorting for
directed graphs and a parent-aware DFS for undirected ones.

#### Returns

`boolean`

***

### hasEdge()

> **hasEdge**(`source`, `target`): `boolean`

Defined in: [graph.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L208)

Checks whether an edge exists from `source` to `target`.

#### Parameters

##### source

`T`

##### target

`T`

#### Returns

`boolean`

***

### hasVertex()

> **hasVertex**(`vertex`): `boolean`

Defined in: [graph.ts:201](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L201)

Checks whether the graph contains a vertex.

#### Parameters

##### vertex

`T`

#### Returns

`boolean`

***

### removeEdge()

> **removeEdge**(`source`, `target`): `boolean`

Defined in: [graph.ts:298](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L298)

Removes the edge from `source` to `target` (and its reverse in an
undirected graph).

#### Parameters

##### source

`T`

##### target

`T`

#### Returns

`boolean`

`true` if a matching edge existed and was removed.

***

### removeVertex()

> **removeVertex**(`vertex`): `boolean`

Defined in: [graph.ts:281](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L281)

Removes a vertex and every edge that touches it.

#### Parameters

##### vertex

`T`

#### Returns

`boolean`

`true` if the vertex existed and was removed.

***

### toAdjacencyMatrix()

> **toAdjacencyMatrix**(): `object`

Defined in: [graph.ts:751](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L751)

Converts the graph to a dense adjacency-matrix representation. Absent
edges are `Infinity` and the diagonal is always `0`; self-loop edges are
not reflected in the matrix (0 is the shortest-path convention for a
vertex reaching itself).

#### Returns

`object`

The vertex order and the corresponding weight matrix.

##### matrix

> **matrix**: `number`[][]

##### vertices

> **vertices**: `T`[]

***

### topologicalSort()

> **topologicalSort**(): `T`[] \| `null`

Defined in: [graph.ts:609](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L609)

Performs a topological sort (Kahn's algorithm) of a directed acyclic
graph.

#### Returns

`T`[] \| `null`

The vertices in a valid topological order, or `null` if the
  graph contains a cycle.

#### Throws

If called on an undirected graph.
