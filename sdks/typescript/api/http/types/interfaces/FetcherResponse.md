# Interface: FetcherResponse\<T, S\>

Defined in: packages/http/src/types.ts:981

What the `*Response` verbs (`getResponse`, `postResponse`, ..., `headResponse`)
resolve to: the decoded body with the response it came from. The plain verbs
resolve to its `data`; every verb runs through the same path, so the two never
disagree.

## Type Parameters

### T

`T`

The decoded body: the schema's type with a `schema`, `void` for
  `headResponse`.

### S

`S` *extends* `number` = `number`

The status type; `number` here.

## Properties

### attempts

> `readonly` **attempts**: `number`

Defined in: packages/http/src/types.ts:1010

The attempts the call made, the successful one included.

***

### data

> `readonly` **data**: `T`

Defined in: packages/http/src/types.ts:983

The decoded body, validated against `schema` when one is set; `undefined` for `headResponse`.

***

### durationMs

> `readonly` **durationMs**: `number`

Defined in: packages/http/src/types.ts:1008

How long the whole call took, in milliseconds, from the first attempt to the
decoded body, backoff included. It is read from Effect's `Clock`.

***

### finalUrl

> `readonly` **finalUrl**: `string`

Defined in: packages/http/src/types.ts:1001

The URL of the response the data came from, redacted like `url`, without a
fragment: the last hop's when a redirect was followed (by the fetcher, the
transport or the client), otherwise the request URL. **A redirect's target
was chosen by the server**: a token in its path, or nested inside a
parameter's value, is not redacted.

***

### headers

> `readonly` **headers**: `Headers`

Defined in: packages/http/src/types.ts:991

The final response's headers, as Effect's `Headers`: every value stays
readable, and inspecting the object (logging it, `toJSON`) masks the names
Effect redacts in the inspecting fiber.

***

### redirected

> `readonly` **redirected**: `boolean`

Defined in: packages/http/src/types.ts:1003

Whether a redirect was followed on the way to the final response.

***

### status

> `readonly` **status**: `S`

Defined in: packages/http/src/types.ts:985

The final response's status, after any redirect was followed.

***

### traceId?

> `readonly` `optional` **traceId?**: `string`

Defined in: packages/http/src/types.ts:1015

The trace ID: from the response's `traceparent` when it has one, otherwise
the current span's, as on [FetcherError.traceId](../../errors/classes/FetcherError#traceid).

***

### url

> `readonly` **url**: `string`

Defined in: packages/http/src/types.ts:993

The request URL, redacted as [FetcherError.url](../../errors/classes/FetcherError#url) is, fragment included.
