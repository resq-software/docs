# Function: redirect()

> **redirect**(`location`, `init?`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:385

A redirect to `location`, sent as given (relative or absolute, valid or
not), with an empty body. Status 302 unless `init` says otherwise.

## Parameters

### location

`string`

### init?

[`MockReplyInit`](../interfaces/MockReplyInit)

## Returns

[`MockResponse`](../interfaces/MockResponse)

## Throws

A `TypeError` when `location` is not a string or cannot be a header
  value (a line break, say), and a `RangeError` when the status is not 301,
  302, 303, 307 or 308.
