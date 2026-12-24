# Function: makePrepare()

> **makePrepare**(`target`, `originEntries`, `options`, `idempotencyKey?`, `checked?`): [`PrepareRequest`](../../redirect/type-aliases/PrepareRequest) \| `undefined`

Defined in: [packages/http/src/redirect-policy.ts:103](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L103)

**`Internal`**

Builds the per-attempt hook that checks every request the client sends (the
first one and each redirect hop) against the host lists and adds the headers
scoped to its origin, or `undefined` when neither applies.

The first request is checked again because a custom client's request
preprocessing (`prependUrl`, a rewrite) runs after the pre-flight check and
can change where it goes. A request on the trusted origin (the base URL's or
the page's) of an unchecked relative request remains exempt, as that request
was; a placeholder origin used only to parse a relative URL on a server is not
trusted. Hops to a scheme other
than http(s) are refused, as `fetch` refuses them.

An idempotency key goes on the first request and on every hop to that
request's origin: the origin the client actually sends to, after any rewrite.
Each hop is built from the request as it was before this hook ran, so a key
set here never carries over to a hop by itself. A key the request already
carries does: one from `FetchHttpClient.RequestInit` (merged onto the request
before it is sent) or from a custom client's preprocessing. With the option
set it is the call's only key, so such a key is removed from every request
before the option's key and the hop's origin headers are applied.

Under `future.checkedRedirects` (`checked`) the hook is made even with nothing
else to apply, so a hop the fetcher follows is never sent to a scheme other
than http(s): Bun's `fetch` reads `file:` URLs.

## Parameters

### target

[`RequestTarget`](../../url/interfaces/RequestTarget)

### originEntries

[`CompiledOriginHeaders`](../../url/type-aliases/CompiledOriginHeaders)

### options

[`PreflightOptions`](../../preflight/type-aliases/PreflightOptions)

### idempotencyKey?

`string`

### checked?

`boolean` = `false`

## Returns

[`PrepareRequest`](../../redirect/type-aliases/PrepareRequest) \| `undefined`
