# Interface: OutboundUrlPolicy

Defined in: [controls/address.ts:78](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L78)

Policy for [assertOutboundUrl](../functions/assertOutboundUrl).

## Properties

### allowedHosts?

> `readonly` `optional` **allowedHosts?**: readonly `string`[]

Defined in: [controls/address.ts:83](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L83)

Hosts permitted regardless of classification, compared case-insensitively against
the parsed host. The allowlist the OWASP cheat sheet asks for.

***

### allowedPorts?

> `readonly` `optional` **allowedPorts?**: readonly `number`[]

Defined in: [controls/address.ts:87](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L87)

Ports permitted in addition to the scheme's default. Defaults to none.

***

### allowedProtocols?

> `readonly` `optional` **allowedProtocols?**: readonly `string`[]

Defined in: [controls/address.ts:85](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L85)

Schemes permitted. Defaults to `["https:"]`.

***

### allowPublicHosts?

> `readonly` `optional` **allowPublicHosts?**: `boolean`

Defined in: [controls/address.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L97)

Permit any host not in a reserved range — every public address, and every name.

Defaults to `false`, and that default is the point. A name is not an address: this
function cannot know whether `metadata.example.com` resolves to a public address or
to `169.254.169.254`. With no allowlist and this flag off, a name is refused.
Turning it on converts the control from an allowlist into a denylist over literals
only, which does not stop DNS from pointing inward.
