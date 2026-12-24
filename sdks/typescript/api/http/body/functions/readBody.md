# Function: readBody()

> **readBody**(`response`, `limit`): `Effect`\<[`BodyRead`](../interfaces/BodyRead), `HttpClientError` \| [`BodyTooLarge`](../classes/BodyTooLarge)\>

Defined in: [packages/http/src/body.ts:159](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/body.ts#L159)

Reads `response`'s body once, within `limit`.

- A response with no body (a `HEAD` response, `204`, `205`, or one whose
  stream is absent) reads as empty.
- A body that cannot be read, including one a middleware already locked or
  consumed, fails with the HttpClient's decode error.
- Bytes are counted as the HttpClient hands them out, so a compressed body is
  counted after decompression. Reading stops at the chunk that crosses the
  limit: at most one chunk past it is ever held.
- Stopping early cancels the rest of the body, which releases the connection.
  So does a `fail` limit that a `Content-Length` already exceeds.

## Parameters

### response

`HttpClientResponse`

### limit

[`BodyLimit`](../interfaces/BodyLimit)

## Returns

`Effect`\<[`BodyRead`](../interfaces/BodyRead), `HttpClientError` \| [`BodyTooLarge`](../classes/BodyTooLarge)\>

The bytes kept, or fails with [BodyTooLarge](../classes/BodyTooLarge) (under `fail`) or
  the HttpClient's error when the body cannot be read.
