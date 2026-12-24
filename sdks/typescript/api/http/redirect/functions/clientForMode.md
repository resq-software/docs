# Function: clientForMode()

> **clientForMode**(`client`, `mode`, `maxRedirects`, `prepare`, `finish?`): `HttpClient`

Defined in: packages/http/src/redirect.ts:220

Builds the client that sends one request under `mode`: `follow` adds
`HttpClient.followRedirects` on top of the prepared client. The client is
used as it is when there is neither a `prepare` nor a `finish` step.

## Parameters

### client

`HttpClient`

### mode

[`RedirectMode`](../type-aliases/RedirectMode)

### maxRedirects

`number`

### prepare

[`PrepareRequest`](../type-aliases/PrepareRequest) \| `undefined`

### finish?

[`FinishRequest`](../type-aliases/FinishRequest)

## Returns

`HttpClient`
