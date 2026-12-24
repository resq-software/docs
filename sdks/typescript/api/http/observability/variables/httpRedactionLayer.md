# Variable: httpRedactionLayer

> `const` **httpRedactionLayer**: `Layer.Layer`\<`never`\>

Defined in: [packages/http/src/observability.ts:335](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L335)

Pre-configured Effect `Layer` applying [DEFAULT\_REDACTED\_HEADER\_NAMES](./DEFAULT_REDACTED_HEADER_NAMES)
and [DEFAULT\_REDACTED\_QUERY\_PARAMS](./DEFAULT_REDACTED_QUERY_PARAMS) on top of Effect's built-in defaults.
