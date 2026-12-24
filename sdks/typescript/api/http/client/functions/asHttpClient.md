# Function: asHttpClient()

> **asHttpClient**\<`E`\>(`client`): `HttpClient`

Defined in: [packages/http/src/client.ts:308](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/client.ts#L308)

Turns `client` into an `HttpClient` service value, so a client built with
`HttpClient.withCircuitBreaker` or `HttpClient.withRateLimiter` can be provided
without a cast, in a layer for example:
`Layer.succeed(HttpClient.HttpClient, asHttpClient(client))`.

The client runs as it would if provided directly: its request step
(`mapRequest`, `mapRequestEffect`) runs inside its send step, as Effect
composes them, so what it wraps around its requests (`transformResponse`,
`retryTransient`, a timeout, a fallback) covers that step too, and the
package's own steps run between them as they would.

What the client fails with reaches the fetcher's caller as a `FetcherError` of
kind `transport` whose `reason` names it: `circuit-open` for an open (or half
open) circuit, `rate-limited` for an exceeded limit, including one Effect wraps
in a `TransportError` under `failsWith: "HttpClientError"`, and `client-error`
for anything else, store failures included. A combinator's error is described
in fixed words, since its own message can name a key or a store's address; any
other error keeps its message, scrubbed of URLs as any transport message is.
The error itself is never kept (`cause` stays unset). Effect's own transport
failures stay `network`, the package's own refusals (a redirect it will not
follow, say) are untouched, and so are a timeout, an interruption and a defect.
A nested fetcher call's `FetcherError` is handed on unchanged, as without the
helper. These failures are retried like any transport failure unless
`retryOn` refuses them.

Code that uses the `HttpClient` service directly sees an `HttpClientError`
whose `TransportError` has the client's original error as its cause's `cause`.
The client adds no span of its own.

## Type Parameters

### E

`E` = `never`

## Parameters

### client

`With`\<`HttpClientError` \| `E`, `never`\>

Any client whose requests need no further services (provide
  those first, with `HttpClient.transformResponse(Effect.provide(...))` say)
  and whose error type admits `HttpClientError`, as one built on Effect's
  clients does unless it catches every error: the package's own refusals pass
  through the client's send step.

## Returns

`HttpClient`
