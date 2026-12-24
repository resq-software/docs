# Interface: LoopbackServer

Defined in: packages/http/src/testing/loopback.ts:53

A running loopback server and what it has seen; see [startLoopbackServer](../functions/startLoopbackServer).

## Properties

### errors

> `readonly` **errors**: readonly `unknown`[]

Defined in: packages/http/src/testing/loopback.ts:64

What the handler threw, rejected with or returned instead of a reply, in
order (a frozen copy). Each such request was answered with a 500.

***

### inFlight

> `readonly` **inFlight**: `number`

Defined in: packages/http/src/testing/loopback.ts:66

How many requests are being answered now, until their response ends.

***

### peakInFlight

> `readonly` **peakInFlight**: `number`

Defined in: packages/http/src/testing/loopback.ts:68

The most requests answered at once since start or `reset()`.

***

### port

> `readonly` **port**: `number`

Defined in: packages/http/src/testing/loopback.ts:57

The port it listens on.

***

### requests

> `readonly` **requests**: readonly [`RecordedRequest`](../../handler/interfaces/RecordedRequest)[]

Defined in: packages/http/src/testing/loopback.ts:59

The requests recorded so far, in the order their bodies finished (a frozen copy).

***

### url

> `readonly` **url**: `string`

Defined in: packages/http/src/testing/loopback.ts:55

Its origin, `http://127.0.0.1:<port>`, with no trailing slash.

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Defined in: packages/http/src/testing/loopback.ts:81

Interrupts the handlers still running, cancels reply delays, drops every
open connection (`hang` replies included) and stops listening, so no timer
or handler outlives it. Calling it again returns the same promise.

#### Returns

`Promise`\<`void`\>

***

### reset()

> **reset**(): `void`

Defined in: packages/http/src/testing/loopback.ts:75

Forgets the requests and errors, starts the request index (and so a list
of replies) over, and sets `peakInFlight` to the requests in flight now.
A request recorded before it still gets its answer, but an error its
handler ends with afterwards is not kept: its request is no longer there.

#### Returns

`void`
