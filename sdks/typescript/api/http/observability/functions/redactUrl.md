# Function: redactUrl()

> **redactUrl**(`url`, `extraPatterns?`): `string`

Defined in: [packages/http/src/observability.ts:241](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/observability.ts#L241)

Redact userinfo (`user:pass@`) and sensitive query-parameter values from a
URL string for safe inclusion in error messages, logs, and trace attributes.

Applies [DEFAULT\_REDACTED\_QUERY\_PARAMS](../variables/DEFAULT_REDACTED_QUERY_PARAMS) together with any caller-supplied
`extraPatterns`. Non-matching parameters and the rest of the URL are preserved
verbatim.

## Parameters

### url

`string`

Raw URL or relative path (possibly containing credentials or query parameters).

### extraPatterns?

readonly (`string` \| `RegExp`)[]

Additional query-parameter names or regexes to redact.

## Returns

`string`

The URL string with matching query values replaced by `REDACTED` and
  userinfo replaced by `REDACTED:REDACTED`.

## Example

```ts
redactUrl("https://api.example.com/v1/items?api_key=sk_live_123&page=2");
// → "https://api.example.com/v1/items?api_key=REDACTED&page=2"
```
