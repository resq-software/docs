# Function: encodeRequest()

> **encodeRequest**(`method`, `url`, `body`, `bodyType`, `strict?`): [`EncodedRequest`](../type-aliases/EncodedRequest)

Defined in: [packages/http/src/request-body.ts:88](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-body.ts#L88)

**`Internal`**

Builds the request for `method` and `url` and attaches `body`.

Today's rule attaches it when the method carries one (`POST`, `PUT`, `PATCH`)
and it is not `null` or `undefined`, and drops it otherwise. Under
`future.strictBody` (`strict`), 4.0's: only `undefined` is no body, a `GET` or
`HEAD` body is refused (`body-not-allowed`), any other method sends it, and
checkStrictBody refuses a body `"json"` or `"text"` would not send as
written; what it decided is handed to the encoder, which does not decide
again.

## Parameters

### method

`"GET"` \| `"POST"` \| `"PUT"` \| `"PATCH"` \| `"DELETE"` \| `"OPTIONS"` \| `"HEAD"`

### url

`string`

The wire URL (no fragment).

### body

[`EncodableBody`](../type-aliases/EncodableBody) \| `undefined`

### bodyType

[`BodyType`](../../options/type-aliases/BodyType)

### strict?

`boolean` = `false`

`future.strictBody`.

## Returns

[`EncodedRequest`](../type-aliases/EncodedRequest)
