# Function: preparingEachRequest()

> **preparingEachRequest**(`client`, `prepare`, `holdNonRedirects`, `finish?`): `HttpClient`

Defined in: [packages/http/src/redirect.ts:186](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L186)

Wraps `client` so that every request it sends passes through `prepare` right
before the transport sees it, and, with `holdNonRedirects`, so that a `3xx`
that is not a redirect skips the redirect follower (see [HeldResponse](../classes/HeldResponse)).

The hook sits in the client's send step, not its request preprocessing:
`HttpClient.followRedirects` runs preprocessing once for the first request but
calls the send step for every hop. The hop it hands over is built from the
request as it was before `prepare` ran, so headers added for one origin are not
copied onto the next hop. `finish` runs after `prepare` accepted the request,
on every hop too.

## Parameters

### client

`HttpClient`

### prepare

[`PrepareRequest`](../type-aliases/PrepareRequest) \| `undefined`

### holdNonRedirects

`boolean`

### finish?

[`FinishRequest`](../type-aliases/FinishRequest)

## Returns

`HttpClient`
