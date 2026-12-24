# Function: createHttpRedactionLayer()

> **createHttpRedactionLayer**(`options?`): `Layer`\<`never`\>

Defined in: [packages/http/src/observability.ts:307](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L307)

Build an Effect `Layer` that extends `Headers.CurrentRedactedNames` and
`UrlParams.CurrentRedactedNames` with [DEFAULT\_REDACTED\_HEADER\_NAMES](../variables/DEFAULT_REDACTED_HEADER_NAMES),
[DEFAULT\_REDACTED\_QUERY\_PARAMS](../variables/DEFAULT_REDACTED_QUERY_PARAMS), and any caller-supplied patterns.

Providing this layer ensures Effect's `HttpClient` tracing, logging, and
inspection automatically scrub sensitive headers and query parameters.

## Parameters

### options?

[`HttpRedactionOptions`](../interfaces/HttpRedactionOptions) = `{}`

Optional extra header and query-parameter patterns to redact.

## Returns

`Layer`\<`never`\>

A `Layer` configuring both header and URL-parameter redaction.

## Example

```ts
import { createHttpRedactionLayer, get } from "@resq-systems/http";
import { Effect } from "effect";

const redaction = createHttpRedactionLayer({
  headers: ["x-internal-session"],
  queryParams: ["wsTicket"],
});
const program = get("/api/me").pipe(Effect.provide(redaction));
```
