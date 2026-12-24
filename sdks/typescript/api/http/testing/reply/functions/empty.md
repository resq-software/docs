# Function: empty()

> **empty**(`init?`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:364

A response without content: status 204 unless `init` says otherwise. A
204, 205 or 304 has no body at all, as `fetch` reports it; any other status
has an empty one.

## Parameters

### init?

[`MockReplyInit`](../interfaces/MockReplyInit)

## Returns

[`MockResponse`](../interfaces/MockResponse)

## Throws

A `TypeError` when `init` asks a 204, 205 or 304 to `hang` or
  `reset`, which needs a body, or is otherwise invalid.
