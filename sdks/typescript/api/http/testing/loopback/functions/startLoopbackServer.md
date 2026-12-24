# Function: startLoopbackServer()

> **startLoopbackServer**(`answer`, `options?`): `Promise`\<[`LoopbackServer`](../interfaces/LoopbackServer)\>

Defined in: packages/http/src/testing/loopback.ts:456

Starts an HTTP server on `127.0.0.1`, on a free port, that answers each
request with `answer`: a handler, one reply for every request, or a list of
replies in order.

```ts
const server = await startLoopbackServer(json({ ok: true }));
try {
  await Effect.runPromise(get(`${server.url}/health`).pipe(Effect.provide(FetchHttpClient.layer)));
} finally {
  await server.close();
}
```

Each request is recorded once its body is read, before the handler runs. A
body over `maxRequestBodyBytes` gets a 413 and is neither recorded nor
handled. A handler that throws, rejects or returns something other than a
reply, and a request past the end of a list, get a 500, and the error is
kept in `errors`. A request is recorded once its body has arrived, so the
request index follows the order bodies finish. `networkError()` drops the
connection before answering; an `ending` of `reset` drops it after the
body's bytes.

## Parameters

### answer

[`MockAnswer`](../../handler/type-aliases/MockAnswer)

### options?

[`TestDoubleOptions`](../../handler/interfaces/TestDoubleOptions)

## Returns

`Promise`\<[`LoopbackServer`](../interfaces/LoopbackServer)\>

## Throws

A `TypeError` or `RangeError`, before any server starts, when
  `answer` or `options` is invalid.
