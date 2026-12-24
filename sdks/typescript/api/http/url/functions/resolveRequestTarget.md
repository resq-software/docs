# Function: resolveRequestTarget()

> **resolveRequestTarget**(`url`, `base`, `absoluteInput`): [`RequestTarget`](../interfaces/RequestTarget) \| `undefined`

Defined in: [packages/http/src/url.ts:302](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L302)

Parses the built request URL and decides whether the host lists apply.

The URL is parsed the way the HttpClient will parse it, so the checks judge the
host the request actually goes to. A relative URL the transport cannot resolve
(on a server with `baseUrl: ""`, left for a custom client to complete) is parsed
against a placeholder origin instead.

## Parameters

### url

`string`

The built URL: absolute, or relative when `base` is `""`.

### base

`string`

The resolved base URL (`""` for none).

### absoluteInput

`boolean`

Whether the caller passed an absolute `http(s)` URL.

## Returns

[`RequestTarget`](../interfaces/RequestTarget) \| `undefined`

The resolved target, or `undefined` when the URL cannot be parsed.
