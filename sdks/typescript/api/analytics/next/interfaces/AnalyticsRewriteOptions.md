# Interface: AnalyticsRewriteOptions

Defined in: [next/index.ts:42](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/next/index.ts#L42)

Options for [withAnalyticsRewrites](../functions/withAnalyticsRewrites).

Defaults are tuned for PostHog's US ingestion endpoints; override
`upstream` / `assetsUpstream` for EU regions or self-hosted
deployments.

## Properties

### assetsUpstream?

> `optional` **assetsUpstream?**: `string`

Defined in: [next/index.ts:48](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/next/index.ts#L48)

PostHog static-assets endpoint. Default `"https://us-assets.i.posthog.com"`.

***

### prefix?

> `optional` **prefix?**: `string`

Defined in: [next/index.ts:44](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/next/index.ts#L44)

Local path prefix that proxies to PostHog. Default `"/ingest"`.

***

### upstream?

> `optional` **upstream?**: `string`

Defined in: [next/index.ts:46](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/next/index.ts#L46)

PostHog ingestion endpoint. Default `"https://us.i.posthog.com"`.
