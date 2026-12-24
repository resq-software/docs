# Function: assertFiniteTtl()

> **assertFiniteTtl**(`ttl`, `label?`): `void`

Defined in: [\_utils.ts:279](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/_utils.ts#L279)

Reject a TTL that cannot be scheduled. A non-finite delay produces a task whose
due time never satisfies the drain condition, so the timer would re-arm forever
and the entry would never expire.

## Parameters

### ttl

`number`

The delay in milliseconds.

### label?

`string` = `"expirationTimeMs"`

Option name used in the error message.

## Returns

`void`

## Throws

When `ttl` is `NaN` or infinite.
