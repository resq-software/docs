# Type Alias: TrackArgs\<E\>

> **TrackArgs**\<`E`\> = `E` *extends* keyof [`AnalyticsEvents`](../interfaces/AnalyticsEvents) ? `undefined` *extends* [`AnalyticsEvents`](../interfaces/AnalyticsEvents)\[`E`\] ? \[`properties?`: [`AnalyticsEvents`](../interfaces/AnalyticsEvents)\[`E`\]\] : `object` *extends* [`AnalyticsEvents`](../interfaces/AnalyticsEvents)\[`E`\] ? \[`properties?`: [`AnalyticsEvents`](../interfaces/AnalyticsEvents)\[`E`\]\] : \[`properties`: [`AnalyticsEvents`](../interfaces/AnalyticsEvents)\[`E`\]\] : \[`properties?`: `Record`\<`string`, `unknown`\>\]

Defined in: [index.ts:154](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L154)

Arguments accepted by [Analytics.track](../classes/Analytics#track) after the event name, as a
rest tuple. For a registered event the payload arg is **required** exactly
when its type has at least one required key (`{}` is not assignable to it),
and optional otherwise. Unregistered names accept an optional free-form
property bag.

## Type Parameters

### E

`E` *extends* [`EventName`](./EventName)
