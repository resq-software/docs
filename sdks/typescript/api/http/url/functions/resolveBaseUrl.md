# Function: resolveBaseUrl()

> **resolveBaseUrl**(`option`): \{ `base`: `string`; `ok`: `true`; \} \| \{ `ok`: `false`; `reason`: `string`; \}

Defined in: [packages/http/src/url.ts:232](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L232)

Resolves the `baseUrl` option (or the default) to a string without trailing
slashes.

## Parameters

### option

[`BaseUrl`](../type-aliases/BaseUrl) \| `undefined`

The caller's `baseUrl`, if any. A function is called here.

## Returns

\{ `base`: `string`; `ok`: `true`; \} \| \{ `ok`: `false`; `reason`: `string`; \}

`{ ok: true, base }`, where `base` is `""` for "no prefix", or
  `{ ok: false, reason }` when the value is not an absolute `http(s)` URL.

## Throws

Whatever a `baseUrl` function throws; the caller converts it.
