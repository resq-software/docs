# Type Alias: OutboundUrlVerdict

> **OutboundUrlVerdict** = \{ `allowed`: `true`; `classification`: [`AddressClassification`](./AddressClassification) \| `null`; `url`: `URL`; \} \| \{ `allowed`: `false`; `reason`: [`OutboundRejectionReason`](./OutboundRejectionReason); \}

Defined in: [controls/address.ts:68](https://github.com/resq-software/npm/blob/@resq-systems/security@3.0.4/packages/security/src/controls/address.ts#L68)

Outcome of [assertOutboundUrl](../functions/assertOutboundUrl).

## Union Members

### Type Literal

\{ `allowed`: `true`; `classification`: [`AddressClassification`](./AddressClassification) \| `null`; `url`: `URL`; \}

#### allowed

> `readonly` **allowed**: `true`

#### classification

> `readonly` **classification**: [`AddressClassification`](./AddressClassification) \| `null`

`null` when the host is a name rather than an IP literal.

#### url

> `readonly` **url**: `URL`

***

### Type Literal

\{ `allowed`: `false`; `reason`: [`OutboundRejectionReason`](./OutboundRejectionReason); \}
