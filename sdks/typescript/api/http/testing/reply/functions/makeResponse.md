# Function: makeResponse()

> **makeResponse**(`helper`, `init`, `body`, `contentType`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:262

Builds a frozen, branded response; `body` must already be a private copy.

## Parameters

### helper

`string`

### init

`ResponseInit`

### body

`Uint8Array`\<`ArrayBufferLike`\> \| `undefined`

### contentType

`string` \| `undefined`

## Returns

[`MockResponse`](../interfaces/MockResponse)
