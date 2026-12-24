# Function: pageview()

> **pageview**(`url?`): `void`

Defined in: [index.ts:987](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L987)

Emit a manual pageview through the shared [analytics](../variables/analytics) singleton.
Convenience wrapper over [Analytics.pageview](../classes/Analytics#pageview).

## Parameters

### url?

`string`

Explicit page URL; defaults to the current location.

## Returns

`void`
