# Interface: MockHttpClient

Defined in: packages/http/src/testing/mock-client.ts:56

An in-process client and what it has seen; see [mockHttpClient](../functions/mockHttpClient).

## Properties

### client

> `readonly` **client**: `HttpClient`

Defined in: packages/http/src/testing/mock-client.ts:58

The client itself, for `HttpClient` code or `provideHttpClient`.

***

### inFlight

> `readonly` **inFlight**: `number`

Defined in: packages/http/src/testing/mock-client.ts:64

How many requests are being answered now, their delay included.

***

### layer

> `readonly` **layer**: `Layer`\<`HttpClient`\>

Defined in: packages/http/src/testing/mock-client.ts:60

The client as the `HttpClient` service: `Effect.provide(mock.layer)`.

***

### peakInFlight

> `readonly` **peakInFlight**: `number`

Defined in: packages/http/src/testing/mock-client.ts:66

The most requests answered at once since creation or `reset()`.

***

### requests

> `readonly` **requests**: readonly [`RecordedRequest`](../../handler/interfaces/RecordedRequest)[]

Defined in: packages/http/src/testing/mock-client.ts:62

The requests recorded so far, in the order their bodies were read (a frozen copy).

## Methods

### reset()

> **reset**(): `void`

Defined in: packages/http/src/testing/mock-client.ts:71

Forgets the requests received, starts the request index (and so a list of
replies) over, and sets `peakInFlight` to the requests in flight now.

#### Returns

`void`
