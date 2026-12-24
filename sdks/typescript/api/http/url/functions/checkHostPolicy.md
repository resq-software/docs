# Function: checkHostPolicy()

> **checkHostPolicy**(`hostname`, `allowedHosts`, `blockedHosts`): `"not-allowed"` \| `"blocked"` \| `undefined`

Defined in: [packages/http/src/url.ts:365](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/url.ts#L365)

Applies the allow and block lists to a hostname.

## Parameters

### hostname

`string`

### allowedHosts

readonly [`HostPattern`](../type-aliases/HostPattern)[] \| `undefined`

### blockedHosts

readonly [`HostPattern`](../type-aliases/HostPattern)[] \| `undefined`

## Returns

`"not-allowed"` \| `"blocked"` \| `undefined`

`undefined` when the host passes, otherwise why it was rejected.
