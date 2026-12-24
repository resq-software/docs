# Function: isPubliclyRoutableAddress()

> **isPubliclyRoutableAddress**(`host`): `boolean`

Defined in: [controls/address.ts:321](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L321)

Whether a host is an IP literal in a publicly routable range.

## Parameters

### host

`string`

Hostname or IP literal.

## Returns

`boolean`

`true` only for a routable IP literal. A domain name returns `false`, because
  this function cannot know what it resolves to.
