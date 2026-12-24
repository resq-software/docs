# Function: checkCorsResponsePolicy()

> **checkCorsResponsePolicy**(`policy`): `string`

Defined in: [controls/origin.ts:211](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/origin.ts#L211)

Reject the CORS combinations that browsers treat as an error and servers still ship:
`Access-Control-Allow-Origin: *` or `null` together with
`Access-Control-Allow-Credentials: true`.

Call it where response headers are assembled, so the mistake fails a test rather than
reaching production.

## Parameters

### policy

[`CorsResponsePolicy`](../interfaces/CorsResponsePolicy)

The headers about to be sent.

## Returns

`string`

`null` when the combination is safe, otherwise a message naming the problem.
