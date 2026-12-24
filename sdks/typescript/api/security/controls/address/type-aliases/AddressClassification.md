# Type Alias: AddressClassification

> **AddressClassification** = `"unspecified"` \| `"loopback"` \| `"private"` \| `"link_local"` \| `"carrier_nat"` \| `"multicast"` \| `"broadcast"` \| `"documentation"` \| `"benchmarking"` \| `"unique_local"` \| `"teredo"` \| `"six_to_four"` \| `"nat64"` \| `"reserved"` \| `"public"`

Defined in: [controls/address.ts:37](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L37)

What an address is reserved for, per the IANA special-purpose registries.

`public` means "in no special-purpose range" — routable on the internet. Every other
value is a reason not to fetch it from a server.
