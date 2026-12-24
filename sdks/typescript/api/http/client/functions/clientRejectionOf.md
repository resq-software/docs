# Function: clientRejectionOf()

> **clientRejectionOf**(`error`): [`ClientRejection`](../classes/ClientRejection) \| `undefined`

Defined in: [packages/http/src/client.ts:87](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/client.ts#L87)

Returns the [ClientRejection](../classes/ClientRejection) behind an HttpClient error, if there is
one: only a client provided through [asHttpClient](./asHttpClient) reports one.

## Parameters

### error

`unknown`

## Returns

[`ClientRejection`](../classes/ClientRejection) \| `undefined`
