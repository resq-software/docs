# Interface: HttpRedactionOptions

Defined in: [packages/http/src/observability.ts:38](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L38)

Configuration for [createHttpRedactionLayer](../functions/createHttpRedactionLayer).

Supplied patterns are appended to Effect's built-in redaction defaults rather
than replacing them, so standard secrets (`authorization`, `cookie`,
`x-api-key`, `X-Amz-Signature`, etc.) remain redacted automatically.

## Properties

### headers?

> `readonly` `optional` **headers?**: readonly (`string` \| `RegExp`)[]

Defined in: [packages/http/src/observability.ts:40](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L40)

Additional header names or regexes to redact in Effect HTTP inspection and spans.

***

### queryParams?

> `readonly` `optional` **queryParams?**: readonly (`string` \| `RegExp`)[]

Defined in: [packages/http/src/observability.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L42)

Additional query-parameter names or regexes to redact in URLs, spans, and errors.
