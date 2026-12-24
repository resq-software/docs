# Function: checkHostPolicies()

> **checkHostPolicies**(`hostname`, `client`, `allowedHosts`, `blockedHosts`): `"not-allowed"` \| `"blocked"` \| `undefined`

Defined in: [packages/http/src/preflight.ts:469](https://github.com/resq-software/npm/blob/@resq-systems/http@3.7.0/packages/http/src/preflight.ts#L469)

**`Internal`**

Applies a `makeFetcher` client's host lists, then the call's own. The
client's come first, so a host they refuse is refused whatever the call's
lists hold, even one that is not a list. A host must be on both allow-lists,
when both have entries, and on neither block list.

## Parameters

### hostname

`string`

### client

[`ClientPolicy`](../../options/interfaces/ClientPolicy) \| `undefined`

### allowedHosts

readonly [`HostPattern`](../../url/type-aliases/HostPattern)[] \| `undefined`

### blockedHosts

readonly [`HostPattern`](../../url/type-aliases/HostPattern)[] \| `undefined`

## Returns

`"not-allowed"` \| `"blocked"` \| `undefined`

`undefined` when the host passes, otherwise why it was rejected.
