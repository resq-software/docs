# Variable: DEFAULT\_REDACTED\_HEADER\_NAMES

> `const` **DEFAULT\_REDACTED\_HEADER\_NAMES**: `ReadonlyArray`\<`string` \| `RegExp`\>

Defined in: packages/http/src/observability.ts:54

Default header name patterns redacted by [httpRedactionLayer](./httpRedactionLayer) in
addition to Effect's built-in defaults (`authorization`, `cookie`,
`set-cookie`, `x-api-key`).
