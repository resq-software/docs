# Function: withMultipartBoundary()

> **withMultipartBoundary**(`request`): `HttpClientRequest`

Defined in: [packages/http/src/redirect-policy.ts:165](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/redirect-policy.ts#L165)

**`Internal`**

`request` without a `Content-Type` header when its body is FormData. Only the
runtime knows the multipart boundary, and it writes
`multipart/form-data; boundary=…` only when no content type is set; a caller's
bare `multipart/form-data` would leave the server unable to parse the body.

Applied wherever headers are set after the body: the caller's `headers`, and
`originHeaders` on every request and redirect hop.

## Parameters

### request

`HttpClientRequest`

## Returns

`HttpClientRequest`
