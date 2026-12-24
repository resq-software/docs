# Function: fromWebResponse()

> **fromWebResponse**(`response`): `Promise`\<[`MockResponse`](../interfaces/MockResponse)\>

Defined in: packages/http/src/testing/reply.ts:458

A reply from a web `Response` a handler returned, its body read in full.
The read is a promise, so it resumes outside `TestClock`.

## Parameters

### response

`Response`

## Returns

`Promise`\<[`MockResponse`](../interfaces/MockResponse)\>

## Throws

A `RangeError` when its status is outside 200 to 599, which the
  handler checks first so that its error can name the request.
