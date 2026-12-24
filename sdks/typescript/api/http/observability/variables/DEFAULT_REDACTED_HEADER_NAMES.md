# Variable: DEFAULT\_REDACTED\_HEADER\_NAMES

> `const` **DEFAULT\_REDACTED\_HEADER\_NAMES**: `ReadonlyArray`\<`string` \| `RegExp`\>

Defined in: [packages/http/src/observability.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L54)

Default header name patterns redacted by [httpRedactionLayer](./httpRedactionLayer) in
addition to Effect's built-in defaults (`authorization`, `cookie`,
`set-cookie`, `x-api-key`).
