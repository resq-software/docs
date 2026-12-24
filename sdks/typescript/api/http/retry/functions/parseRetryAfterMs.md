# Function: parseRetryAfterMs()

> **parseRetryAfterMs**(`response`, `strictRetry`): `Effect`\<`number` \| `undefined`\>

Defined in: [packages/http/src/retry.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/retry.ts#L279)

**`Internal`**

Extracts a server-requested retry delay in milliseconds from a `Retry-After`
header (delta-seconds or an HTTP date) on the statuses it is read on: `429`
and `503`, or every status in [DEFAULT\_RETRY\_STATUSES](../variables/DEFAULT_RETRY_STATUSES) under
`future.strictRetry`.

## Parameters

### response

`HttpClientResponse`

### strictRetry

`boolean`

Whether the call set `future.strictRetry`.

## Returns

`Effect`\<`number` \| `undefined`\>
