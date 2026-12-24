# Interface: PostHogProviderConfig

Defined in: [index.ts:76](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L76)

PostHog provider credentials and init overrides. The `key` is the only
required field; `host`/`uiHost` target non-default (EU or self-hosted)
regions and `options` is merged over the package defaults set in
[Analytics.init](../classes/Analytics#init).

## Properties

### host?

> `optional` **host?**: `string`

Defined in: [index.ts:80](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L80)

Ingestion `api_host`; absence defaults to `https://us.i.posthog.com`. Set for EU or self-hosted regions.

***

### key

> **key**: `string`

Defined in: [index.ts:78](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L78)

PostHog project API key (`phc_…`). The only required field.

***

### options?

> `optional` **options?**: `Partial`\<`PostHogConfig`\>

Defined in: [index.ts:84](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L84)

Raw `posthog-js` init options merged *over* the package defaults, so a key set here wins.

***

### uiHost?

> `optional` **uiHost?**: `string`

Defined in: [index.ts:82](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L82)

PostHog app host for toolbar/session links; absence leaves PostHog's own default.
