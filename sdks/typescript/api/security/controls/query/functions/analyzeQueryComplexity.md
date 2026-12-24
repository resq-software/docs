# Function: analyzeQueryComplexity()

> **analyzeQueryComplexity**(`query`, `limits?`): [`QueryComplexity`](../interfaces/QueryComplexity)

Defined in: [controls/query.ts:163](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/query.ts#L163)

Measure a GraphQL-shaped query against structural limits.

One linear pass counting brace depth, aliases, and field tokens. This is a *bound*,
not a parser: it does not validate the document, resolve fragments, or account for
list multipliers, so a production GraphQL server should still run a cost-analysis
plugin. What it catches is the cheap denial-of-service shape — deeply nested
recursive selections and mass aliasing — before the query reaches a resolver.

String literals and `#` comments are skipped, so a brace inside `"{ }"` cannot
inflate the depth. The alias count is approximate: argument colons inside parens are
also preceded by a word and are counted too.

## Parameters

### query

`string`

The query document.

### limits?

[`QueryComplexityLimits`](../interfaces/QueryComplexityLimits) = `{}`

See [QueryComplexityLimits](../interfaces/QueryComplexityLimits).

## Returns

[`QueryComplexity`](../interfaces/QueryComplexity)

The measured [QueryComplexity](../interfaces/QueryComplexity). Never throws.

## Example

```ts
const complexity = analyzeQueryComplexity(req.body.query, { maxDepth: 8 });
if (!complexity.withinLimits) {
  return new Response(`Query too complex: ${complexity.exceeded.join(", ")}`, {
    status: 400,
  });
}
```
