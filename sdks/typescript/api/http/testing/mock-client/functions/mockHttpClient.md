# Function: mockHttpClient()

> **mockHttpClient**(`answer`, `options?`): [`MockHttpClient`](../interfaces/MockHttpClient)

Defined in: packages/http/src/testing/mock-client.ts:429

An in-process `HttpClient` that answers each request with `answer`: a
handler, one reply for every request, or a list of replies in order.

```ts
const mock = mockHttpClient([text("busy", { status: 503 }), json({ id: 1 })]);
const user = await Effect.runPromise(get("https://api.test/users/1").pipe(Effect.provide(mock.layer)));
expect(mock.requests.map((request) => request.path)).toEqual(["/users/1", "/users/1"]);
```

Each request is recorded once its body is read (up to
`maxRequestBodyBytes`; a form counts its names, values and file sizes),
before the handler runs, so the request index follows the order bodies
finish. Delays use `Effect.sleep` and bodies are read from memory, so the
whole call runs under `TestClock` unless the request body is a `Blob` or a
web stream, or the handler returns a promise or a web `Response`: each of
those is read through a promise, which resumes outside it. A HEAD response
has no body, as fetch reports it. A handler that throws, rejects or returns
something other than a reply, and a request past the end of a list, end the
call with a defect naming the request: a mistake in the test, never a
response.

## Parameters

### answer

[`MockAnswer`](../../handler/type-aliases/MockAnswer)

### options?

[`TestDoubleOptions`](../../handler/interfaces/TestDoubleOptions)

## Returns

[`MockHttpClient`](../interfaces/MockHttpClient)

## Throws

A `TypeError` or `RangeError` when `answer` or `options` is invalid.
