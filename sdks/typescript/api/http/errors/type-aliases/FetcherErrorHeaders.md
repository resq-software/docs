# Type Alias: FetcherErrorHeaders

> **FetcherErrorHeaders** = `{ readonly [Name in StatusErrorHeaderName]?: string }`

Defined in: [packages/http/src/errors.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/errors.ts#L162)

The headers on [FetcherError.headers](../classes/FetcherError#headers): each name in
[STATUS\_ERROR\_HEADERS](../variables/STATUS_ERROR_HEADERS) the response carried, with its value as the
`HttpClient` gave it (`location` and `link` redacted).
