# Interface: GA4ProviderConfig

Defined in: [index.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L93)

GA4 provider config. `measurementId` is the branded [Ga4MeasurementId](../../resq/type-aliases/Ga4MeasurementId)
so only a sanitized ID reaches gtag; `domains` seeds the cross-subdomain
linker allow-list. Build one ergonomically with `ga4Stream` from
`@resq-systems/analytics/next`.

## Properties

### configParams?

> `optional` **configParams?**: [`GtagConfigParams`](./GtagConfigParams)

Defined in: [index.ts:107](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L107)

Extra GA4 fields for the stream, sent on every `gtag("config", …)` command
this package issues: at boot, and again with `user_id` from
[Analytics.identify](../classes/Analytics#identify) / [Analytics.reset](../classes/Analytics#reset). Merged over the
`linker` built from `domains`, so a key set here wins. Absence sends only
the package-built params.

#### Example

```ts
`{ allow_google_signals: false, allow_ad_personalization_signals: false }`
```

***

### domains?

> `optional` **domains?**: `LiteralUnion`\<`"resq.software"` \| `"research.resq.software"` \| `"viz.resq.software"`\>[]

Defined in: [index.ts:97](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L97)

Cross-subdomain linker allow-list for gtag's `linker.domains`; absence or `[]` skips linker setup entirely.

***

### measurementId

> **measurementId**: [`Ga4MeasurementId`](../../resq/type-aliases/Ga4MeasurementId)

Defined in: [index.ts:95](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L95)

Branded, sanitized GA4 Measurement ID; mint via [sanitizeGa4Id](../../resq/functions/sanitizeGa4Id).
