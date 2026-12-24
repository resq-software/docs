# Function: assertOutboundUrl()

> **assertOutboundUrl**(`candidate`, `policy?`): [`OutboundUrlVerdict`](../type-aliases/OutboundUrlVerdict)

Defined in: [controls/address.ts:380](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L380)

Decide whether a server may fetch a caller-supplied URL.

The control the SSRF rules name. Those rules match literal addresses inside a string;
this decides whether the request should be made at all.

**Default deny, exhaustively.** Every path ends in an explicit allow or an explicit
refusal. That is deliberate: `classifyAddress` returns `null` for every domain name, so
a policy shaped "reject non-public *literals*" silently permits every name — the exact
fail-open this control exists to prevent. With no `allowedHosts` and `allowPublicHosts`
off, a name is refused.

**A pre-connection check, and it cannot be more.** The name is resolved by the network
stack after this returns, so DNS may answer differently then (rebinding); redirects
need the same check applied per hop; neither is closable by a synchronous function.
Network-layer egress control remains the durable fix — this narrows the window rather
than shutting it.

**Non-special schemes.** WHATWG URL does not canonicalise the host of a scheme such as
`foo:`, so `foo://0x7f.1/` keeps its numeric spelling. A host whose last label is
numeric (decimal, `0x` hex, octal) is refused as `address_not_routable`, allowlisted or
not. Prefer special schemes (`https:`) in `allowedProtocols`.

## Parameters

### candidate

`string` \| `URL`

The URL to fetch, as text or a parsed `URL`.

### policy?

[`OutboundUrlPolicy`](../interfaces/OutboundUrlPolicy) = `{}`

See [OutboundUrlPolicy](../interfaces/OutboundUrlPolicy). Defaults refuse everything not named.

## Returns

[`OutboundUrlVerdict`](../type-aliases/OutboundUrlVerdict)

A discriminated verdict. Never throws.

## Example

```ts
const verdict = assertOutboundUrl(webhookUrl, { allowedHosts: ["hooks.partner.example"] });
if (!verdict.allowed) return reject(verdict.reason);
await fetch(verdict.url);
```
