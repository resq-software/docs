# Function: bytes()

> **bytes**(`value`, `init?`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:341

A binary response with `content-type: application/octet-stream`. The bytes
are copied, so changing `value` afterwards changes nothing. Status 200
unless `init` says otherwise.

## Parameters

### value

`ArrayBuffer` \| `Uint8Array`\<`ArrayBufferLike`\>

### init?

[`MockReplyInit`](../interfaces/MockReplyInit)

## Returns

[`MockResponse`](../interfaces/MockResponse)

## Throws

A `TypeError` when `value` is not a `Uint8Array` or `ArrayBuffer`,
  or `init` is invalid.
