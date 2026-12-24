# Interface: AnalyticsProviderProps

Defined in: [react/index.ts:62](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L62)

Props for [AnalyticsProvider](../functions/AnalyticsProvider).

## Properties

### children?

> `optional` **children?**: `ReactNode`

Defined in: [react/index.ts:77](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L77)

Wrapped tree.

***

### config

> **config**: [`AnalyticsConfig`](../../index/interfaces/AnalyticsConfig)

Defined in: [react/index.ts:69](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L69)

Provider configuration — PostHog/GA4 credentials,
cross-subdomain cookie domain, debug flag, etc. Read once on
mount; later prop changes do **not** re-initialise the
singleton (use [reset](../../index/functions/reset) + a remount if you need that).

***

### deferUntilIdle?

> `optional` **deferUntilIdle?**: `boolean`

Defined in: [react/index.ts:75](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L75)

Wait for `requestIdleCallback` before booting analytics so it
never sits on the LCP critical path. Defaults to `true`. Set
to `false` only when you need first-paint events captured.
