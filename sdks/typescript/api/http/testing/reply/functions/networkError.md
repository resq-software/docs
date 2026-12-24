# Function: networkError()

> **networkError**(`init?`): [`MockNetworkError`](../interfaces/MockNetworkError)

Defined in: packages/http/src/testing/reply.ts:423

A transport failure before any response arrives, which the fetcher reports
as `kind: "transport"` with `reason: "network"`. `mockHttpClient` fails with
Effect's `TransportError`;
the loopback server drops the connection, so `message` reaches only the mock.

## Parameters

### init?

[`MockNetworkErrorInit`](../interfaces/MockNetworkErrorInit)

## Returns

[`MockNetworkError`](../interfaces/MockNetworkError)

## Throws

A `TypeError` or `RangeError` when `init` is invalid.
