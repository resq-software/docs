# Function: isRequestInit()

> **isRequestInit**(`init`): `init is object`

Defined in: [packages/http/src/request-call.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/request-call.ts#L82)

**`Internal`**

Whether `init` is an options object `request()` can read: not `null`, not an
array, and not one that refuses every read (a revoked `Proxy`, whose
prototype cannot be read either).

## Parameters

### init

`unknown`

## Returns

`init is object`
