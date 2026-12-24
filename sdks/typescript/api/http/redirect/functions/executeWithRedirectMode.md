# Function: executeWithRedirectMode()

> **executeWithRedirectMode**\<`E`, `R`\>(`client`, `request`, `mode`): `Effect`\<`HttpClientResponse`, `E`, `R`\>

Defined in: [packages/http/src/redirect.ts:277](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect.ts#L277)

Sends `request` through `client` under `mode`.

Outside `transport` mode, `fetch` is asked not to follow redirects
(`FetchHttpClient.RequestInit` gets `redirect: "manual"`, keeping the
caller's other fields), so that the redirect follower sees every hop. The
caller's `RequestInit.headers` are moved onto the request (its own headers
still win): the transport would otherwise add them to every hop, `Authorization`
included, even after a hop leaves the origin, where the follower strips the
request's credentials. Their names join the redacted header names while the
request is sent: only the transport saw them before, so a span attribute or
error that names request headers must not show their values.

Clients that are not fetch-based ignore `RequestInit`; Node's `http` client
never followed redirects, so in `follow` mode it now follows them, checked.

## Type Parameters

### E

`E`

### R

`R`

## Parameters

### client

`With`\<`E`, `R`\>

### request

`HttpClientRequest`

### mode

[`RedirectMode`](../type-aliases/RedirectMode)

## Returns

`Effect`\<`HttpClientResponse`, `E`, `R`\>
