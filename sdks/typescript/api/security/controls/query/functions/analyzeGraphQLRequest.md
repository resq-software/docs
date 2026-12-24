# Function: analyzeGraphQLRequest()

> **analyzeGraphQLRequest**(`body`, `limits?`): [`GraphQLRequestAnalysis`](../interfaces/GraphQLRequestAnalysis)

Defined in: [controls/query.ts:537](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L537)

Measure a whole GraphQL *request*, including batches.

[analyzeQueryComplexity](./analyzeQueryComplexity) measures one document, which leaves two ways past it,
both measured against this package:

- The documented call, `analyzeQueryComplexity(req.body.query, …)`, reads `undefined`
  when a client posts an **array** batch — so a 250-operation request measured
  `{ depth: 0, fields: 0, withinLimits: true }`. A total pass that does not even trip
  the length bound.
- Passing the raw body instead does not help: the scanner skips everything between
  JSON quotes, so the same batch measured `fields: 0`.

Alias batching *inside* one document is already bounded and needs nothing here — 300
aliased selections report `exceeded: ["aliases", "fields"]`.

Accepts a parsed body (`{ query }`, or an array of them) or the raw JSON text, and
delegates per-document measurement to [analyzeQueryComplexity](./analyzeQueryComplexity), so existing
callers and limits keep their meaning.

Still a bound rather than a parser: run a cost-analysis plugin in the server too.

## Parameters

### body

`unknown`

The request body, parsed or raw.

### limits?

[`GraphQLRequestLimits`](../interfaces/GraphQLRequestLimits) = `{}`

Per-document limits, plus `maxOperations` and `maxDocuments`.

## Returns

[`GraphQLRequestAnalysis`](../interfaces/GraphQLRequestAnalysis)

The measured [GraphQLRequestAnalysis](../interfaces/GraphQLRequestAnalysis). Never throws.

## Example

```ts
const analysis = analyzeGraphQLRequest(req.body);
if (!analysis.withinLimits) {
  return new Response("Request rejected: " + analysis.exceeded.join(", "), { status: 400 });
}
```
