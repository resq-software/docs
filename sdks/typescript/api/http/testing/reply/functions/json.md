# Function: json()

> **json**(`value`, `init?`): [`MockResponse`](../interfaces/MockResponse)

Defined in: packages/http/src/testing/reply.ts:307

A JSON response: `value` serialized with `JSON.stringify`, and
`content-type: application/json`. Status 200 unless `init` says otherwise.

## Parameters

### value

`unknown`

### init?

[`MockReplyInit`](../interfaces/MockReplyInit)

## Returns

[`MockResponse`](../interfaces/MockResponse)

## Throws

A `TypeError` when `value` has no JSON form (`undefined`, a
  function, a symbol) or cannot be serialized (a `BigInt`, a cycle), or when
  `init` is invalid.
