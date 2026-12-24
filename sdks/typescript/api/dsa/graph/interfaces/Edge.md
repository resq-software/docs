# Interface: Edge\<T, M\>

Defined in: [graph.ts:45](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L45)

Edge in the graph.

## Type Parameters

### T

`T`

Type of vertex identifiers.

### M

`M` = `Record`\<`string`, `unknown`\>

Shape of the optional structured metadata. Defaults to
  `Record<string, unknown>` so unparameterised `Edge<T>` keeps the previous
  loosely-typed metadata; supply a concrete `M` for typed reads.

## Properties

### metadata?

> `optional` **metadata?**: `M`

Defined in: [graph.ts:51](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L51)

Optional metadata, typed as `M`.

***

### target

> **target**: `T`

Defined in: [graph.ts:47](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L47)

Target vertex

***

### weight

> **weight**: `number`

Defined in: [graph.ts:49](https://github.com/resq-software/npm/blob/@resq-systems/dsa@3.0.2/packages/dsa/src/graph.ts#L49)

Edge weight (default: 1)
