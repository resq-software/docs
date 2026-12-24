# Interface: GraphQLRequestAnalysis

Defined in: [controls/query.ts:290](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L290)

Result of [analyzeGraphQLRequest](../functions/analyzeGraphQLRequest).

## Properties

### documents

> `readonly` **documents**: `number`

Defined in: [controls/query.ts:292](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L292)

Documents found in the request. `1` for an ordinary single query.

***

### exceeded

> `readonly` **exceeded**: readonly `string`[]

Defined in: [controls/query.ts:312](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L312)

Names of the limits exceeded; empty when `withinLimits`.

Per-document names come from [QueryComplexity](./QueryComplexity): `depth`, `aliases`, `fields`,
`length`. Batch-level names are `documents` and `operations`. Two more report that
the body could not be read rather than that a bound was passed, and both mean the
other counts are lower bounds rather than measurements:

- `bodyDepth` — nesting exceeded the internal walk limit, so documents past it were
  never seen.
- `malformedBody` — a `[`-prefixed string was not valid JSON, so a batch could not
  be read at all.

***

### operations

> `readonly` **operations**: `number`

Defined in: [controls/query.ts:294](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L294)

Top-level operations summed across every document.

***

### withinLimits

> `readonly` **withinLimits**: `boolean`

Defined in: [controls/query.ts:298](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L298)

`true` when every limit is satisfied *and* the body was fully readable.

***

### worst

> `readonly` **worst**: [`QueryComplexity`](./QueryComplexity)

Defined in: [controls/query.ts:296](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L296)

The highest per-document complexity in the batch.
