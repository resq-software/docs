# Interface: TracingOptions

Defined in: [packages/http/src/types.ts:209](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L209)

How a call is traced; see [FetcherOptions.tracing](./FetcherOptions#tracing).

## Properties

### clientSpan?

> `readonly` `optional` **clientSpan?**: `boolean`

Defined in: [packages/http/src/types.ts:234](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/types.ts#L234)

Whether Effect's own `HttpClient` span is made for each request the call
sends (default `true`). That span's exit holds the raw `HttpClientResponse`,
with the unredacted URL and headers, for any tracer to export. With `false`
the call is traced only by the package's own span, whose exit holds nothing
from the response, and the package writes `traceparent` and `b3` from that
span onto each request (each redirect hop included), as Effect would have
written them from its own: not when the tracer is disabled,
`Tracer.DisablePropagation` is set, `HttpClient.TracerPropagationEnabled`
is `false` or your `HttpClient.TracerDisabledWhen` skips the request. Like
Effect's write, it replaces a `traceparent` or `b3` the request already
carries.

The setting covers everything the client runs while it sends: an
`HttpClient` request a custom client makes from inside its send step gets
no Effect span and no trace headers either. A fetcher call made there is its
own call, and follows its own `tracing` option.

A client that provides `HttpClient.TracerDisabledWhen` itself, inside its
own send step, replaces the package's setting: Effect then makes its span
for the requests that predicate does not skip, and writes the headers. A
request it skips keeps the package's headers if the client provided the
predicate after the request was prepared (as `HttpClient.transform` does).
