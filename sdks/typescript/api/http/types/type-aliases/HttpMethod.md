# Type Alias: HttpMethod

> **HttpMethod** = `Schema.Schema.Type`\<*typeof* `HttpMethod`\>

Defined in: [packages/http/src/types.ts:1048](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L1048)

The HTTP verbs [fetcher](../../fetcher/functions/fetcher) can issue: `GET`, `POST`, `PUT`, `PATCH`,
`DELETE`, `OPTIONS`, `HEAD`. Always upper-case — buildRequest matches
these literals exactly and has no case-folding fallback.
