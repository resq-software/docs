# Function: AnalyticsProvider()

> **AnalyticsProvider**(`__namedParameters`): `ReactNode`

Defined in: [react/index.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L126)

Record the analytics config once on mount and render `children`. Providers
boot only once the visitor has accepted analytics — either earlier (a stored
decision) or later through [useConsent](./useConsent) / [useConsentBanner](./useConsentBanner).

Idempotent — repeat mounts (e.g. fast-refresh, tree-rebuild) are
detected via a ref guard and do not re-initialise PostHog / GA4.

The boot is fire-and-forget: the init promise is not awaited, so a rejected
init (see [Analytics.init](../../index/classes/Analytics#init)) surfaces as an unhandled rejection rather
than an error thrown from render. Toggling `deferUntilIdle` after mount has no
effect — init runs at most once.

## Parameters

### \_\_namedParameters

[`AnalyticsProviderProps`](../interfaces/AnalyticsProviderProps)

## Returns

`ReactNode`

## Examples

**Default (idle-deferred boot)**

```tsx
<AnalyticsProvider config={config}>
  <App />
</AnalyticsProvider>
```

**Eager boot for first-paint events**

```tsx
<AnalyticsProvider config={config} deferUntilIdle={false}>
  <App />
</AnalyticsProvider>
```
