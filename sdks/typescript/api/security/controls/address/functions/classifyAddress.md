# Function: classifyAddress()

> **classifyAddress**(`host`): [`AddressClassification`](../type-aliases/AddressClassification)

Defined in: [controls/address.ts:288](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L288)

Classify a host as an IP address range, or `null` when it is not an IP literal.

`null` is the answer for every domain name, and a caller must treat it as *unknown*
rather than safe — conflating the two is the classic fail-open in this kind of check.
[assertOutboundUrl](./assertOutboundUrl) handles it explicitly.

IPv4-mapped IPv6 addresses are unwrapped and classified by the address they carry, so
`::ffff:169.254.169.254` is `link_local` rather than merely "some IPv6 address". That
form matters in practice: `new URL("http://[::ffff:169.254.169.254]/").hostname`
returns the bracketed, hex-compressed `[::ffff:a9fe:a9fe]`, which a string check misses.

## Parameters

### host

`string`

Hostname or IP literal, with or without IPv6 brackets.

## Returns

[`AddressClassification`](../type-aliases/AddressClassification)

The classification, or `null` when `host` is not an IP literal.

## Example

```ts
classifyAddress("169.254.169.254");      // "link_local"
classifyAddress("172.32.0.1");           // "public" — just outside 172.16/12
classifyAddress("[::ffff:a9fe:a9fe]");   // "link_local"
classifyAddress("metadata.example.com"); // null — a name, not an address
```
