# Function: decodeText()

> **decodeText**(`bytes`, `contentType`): `string`

Defined in: packages/http/src/body.ts:297

A `2xx` body as text for `responseType: "text"`: decoded with the charset its
`Content-Type` names when `TextDecoder` knows the label, and as UTF-8
otherwise (an empty, unknown or `replacement` label included), a leading
byte-order mark dropped and malformed bytes replaced.

## Parameters

### bytes

`Uint8Array`

### contentType

`string` \| `undefined`

## Returns

`string`
