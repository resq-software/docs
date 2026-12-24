# Function: redactUrlWithPatterns()

> **redactUrlWithPatterns**(`url`, `patterns`): `string`

Defined in: packages/http/src/observability.ts:155

**`Internal`**

Redacts userinfo, query values, and fragment values of `url` whose names match
`patterns` (strings: exact, case-insensitive; RegExps: tested against the
decoded name). Shared by every redaction path so the query and the fragment
always follow the same rules.

## Parameters

### url

`string`

### patterns

readonly (`string` \| `RegExp`)[]

## Returns

`string`
