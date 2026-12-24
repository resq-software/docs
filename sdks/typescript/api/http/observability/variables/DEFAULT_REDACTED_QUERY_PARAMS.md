# Variable: DEFAULT\_REDACTED\_QUERY\_PARAMS

> `const` **DEFAULT\_REDACTED\_QUERY\_PARAMS**: `ReadonlyArray`\<`string` \| `RegExp`\>

Defined in: [packages/http/src/observability.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L82)

Default query-parameter (and URL-fragment parameter) redaction rules, applied in
error URLs, span attributes, and [httpRedactionLayer](./httpRedactionLayer).

Matching is case-insensitive and substring-based, so it covers the many
spellings credentials take in the wild (`password`, `client_secret`,
`x-api-key`, `Authorization`, `oauth_verifier`, `sessionId`, `jwt`, ...)
rather than a closed list of names. Short, collision-prone names (`key`,
`sig`, `code`, `sid`, `otp`, `state`, `challenge`) match exactly. Any name
ending in `key` (`apiKey`, `licenseKey`, `signing_key`) is redacted.

Only parameter names are matched. A secret nested inside another value (a
callback URL in `?next=`), a path parameter (`;jsessionid=`) or a pair with no
name (`?=value`) is not redacted; pass a pattern of your own for those.

Redaction only affects what is logged, traced, or placed in errors; the request
on the wire is never altered, so these rules deliberately err on the side of
over-redacting.
