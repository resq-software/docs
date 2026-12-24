# Type Alias: EventName

> **EventName** = keyof [`AnalyticsEvents`](../interfaces/AnalyticsEvents) *extends* `never` ? `string` : keyof [`AnalyticsEvents`](../interfaces/AnalyticsEvents) \| `string` & `object`

Defined in: [index.ts:143](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L143)

The set of trackable event names. Falls back to plain `string` until a
consumer augments [AnalyticsEvents](../interfaces/AnalyticsEvents); once augmented, it becomes the
union of registered keys plus `(string & {})` so ad-hoc names still compile
while registered names autocomplete.
