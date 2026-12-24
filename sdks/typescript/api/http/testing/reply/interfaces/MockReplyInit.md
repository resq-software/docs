# Interface: MockReplyInit

Defined in: packages/http/src/testing/reply.ts:48

What every response helper accepts besides its body.

## Properties

### delayMs?

> `readonly` `optional` **delayMs?**: `number`

Defined in: packages/http/src/testing/reply.ts:58

Milliseconds to wait before the headers arrive. `mockHttpClient` waits
with `Effect.sleep`, so `TestClock` controls it; the loopback server
waits in real time. Defaults to 0.

***

### ending?

> `readonly` `optional` **ending?**: [`MockBodyEnding`](../type-aliases/MockBodyEnding)

Defined in: packages/http/src/testing/reply.ts:60

How the body ends; see [MockBodyEnding](../type-aliases/MockBodyEnding). Defaults to `complete`.

***

### headers?

> `readonly` `optional` **headers?**: [`MockHeadersInit`](../type-aliases/MockHeadersInit)

Defined in: packages/http/src/testing/reply.ts:52

Headers to send. A `content-type` here replaces the helper's own.

***

### status?

> `readonly` `optional` **status?**: `number`

Defined in: packages/http/src/testing/reply.ts:50

The status, an integer from 200 to 599; each helper has its own default.
