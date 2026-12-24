# Interface: AnalyticsConfig

Defined in: [index.ts:115](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L115)

Top-level analytics configuration passed to [Analytics.init](../classes/Analytics#init). Both
providers are optional so a consumer can run PostHog only, GA4 only, or
neither (e.g. `disabled` in preview environments).

## Properties

### cookieDomain?

> `optional` **cookieDomain?**: [`CookieDomain`](../../resq/type-aliases/CookieDomain)

Defined in: [index.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L126)

Cross-subdomain cookie domain in normalized leading-dot form. Typed as the
nominal [CookieDomain](../../resq/type-aliases/CookieDomain) so a bare host string is a compile error here:
mint one with [toCookieDomain](../../resq/functions/toCookieDomain) / [inferCookieDomain](../functions/inferCookieDomain) or take it
from [resolveResqCookieDomain](../../resq/functions/resolveResqCookieDomain).

***

### debug?

> `optional` **debug?**: `boolean`

Defined in: [index.ts:134](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L134)

When `true`, `track`/`identify` log to `console.debug` before dispatch — even while `disabled`.

***

### disabled?

> `optional` **disabled?**: `boolean`

Defined in: [index.ts:132](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L132)

Kill switch: when `true`, [Analytics.init](../classes/Analytics#init) boots no providers and
every dispatch method becomes a no-op (debug logging still fires). Use for
preview/CI environments.

***

### ga4?

> `optional` **ga4?**: [`GA4ProviderConfig`](./GA4ProviderConfig)

Defined in: [index.ts:119](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L119)

GA4 provider; omit to run without GA4. Build one with `ga4Stream`.

***

### posthog?

> `optional` **posthog?**: [`PostHogProviderConfig`](./PostHogProviderConfig)

Defined in: [index.ts:117](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L117)

PostHog provider; omit to run without PostHog.
