# Function: text()

> **text**(`value`, `init?`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:326

A text response with `content-type: text/plain; charset=utf-8`. Status 200
unless `init` says otherwise.

## Parameters

### value

`string`

### init?

[`MockReplyInit`](../interfaces/MockReplyInit)

## Returns

[`MockResponse`](../interfaces/MockResponse)

## Throws

A `TypeError` when `value` is not a string or `init` is invalid.
