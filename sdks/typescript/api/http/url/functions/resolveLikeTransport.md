# Function: resolveLikeTransport()

> **resolveLikeTransport**(`url`): `URL` \| `undefined`

Defined in: [packages/http/src/url.ts:281](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L281)

Parses `url` exactly as the HttpClient will before sending it: against the page
base when there is one, otherwise on its own.

## Parameters

### url

`string`

## Returns

`URL` \| `undefined`

The parsed URL, or `undefined` when the transport could not resolve it
  either (a relative URL with no page).
