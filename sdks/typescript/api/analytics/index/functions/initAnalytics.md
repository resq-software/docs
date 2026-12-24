# Function: initAnalytics()

> **initAnalytics**(`config`): `Promise`\<`void`\>

Defined in: [index.ts:951](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L951)

Initialise the shared [analytics](../variables/analytics) singleton. Convenience wrapper over
[Analytics.init](../classes/Analytics#init).

## Parameters

### config

[`AnalyticsConfig`](../interfaces/AnalyticsConfig)

PostHog/GA4 credentials plus cross-subdomain and debug flags.

## Returns

`Promise`\<`void`\>

A promise that resolves once provider bootstrapping has settled, and
  rejects on the same conditions as [Analytics.init](../classes/Analytics#init) (failed `posthog-js`
  import, `posthog.init` throw, or a GA4 start-up throw).
