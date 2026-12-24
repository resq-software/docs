# Interface: UseAnalyticsReturn

Defined in: [react/index.ts:276](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L276)

Return type of [useAnalytics](../functions/useAnalytics).

Bundles the public method surface of the singleton plus a direct
reference to it for advanced callers (e.g. component-level
`groupIdentify`, `featureFlags`).

## Properties

### analytics

> **analytics**: [`Analytics`](../../index/classes/Analytics)

Defined in: [react/index.ts:286](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L286)

Direct singleton reference for advanced PostHog/GA4 features not on this surface.

***

### identify

> **identify**: (`userId`, `traits?`) =&gt; `void`

Defined in: [react/index.ts:280](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L280)

Bind an identity to the current session. Use on sign-in.

Bind an identity on the shared [analytics](../../index/variables/analytics) singleton. Convenience
wrapper over [Analytics.identify](../../index/classes/Analytics#identify).

#### Parameters

##### userId

`string`

The stable user identifier.

##### traits?

`Record`\<`string`, `unknown`\>

Optional user properties / person profile fields.

#### Returns

`void`

***

### pageview

> **pageview**: (`url?`) =&gt; `void`

Defined in: [react/index.ts:284](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L284)

Manually emit a pageview (rarely needed — auto-capture is on by default).

Emit a manual pageview through the shared [analytics](../../index/variables/analytics) singleton.
Convenience wrapper over [Analytics.pageview](../../index/classes/Analytics#pageview).

#### Parameters

##### url?

`string`

Explicit page URL; defaults to the current location.

#### Returns

`void`

***

### reset

> **reset**: () =&gt; `void`

Defined in: [react/index.ts:282](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L282)

Clear identity + provider state. Use on sign-out.

Clear identity and state on the shared [analytics](../../index/variables/analytics) singleton.
Convenience wrapper over [Analytics.reset](../../index/classes/Analytics#reset).

#### Returns

`void`

***

### track

> **track**: \<`E`\>(`event`, ...`args`) =&gt; `void`

Defined in: [react/index.ts:278](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L278)

Type-safe `track(event, props)` — extend `AnalyticsEvents` for typed events.

Emit an event to every configured provider. Registered events (via
[AnalyticsEvents](../../index/interfaces/AnalyticsEvents) augmentation) get a typed, sometimes-required
payload; ad-hoc names accept an optional free-form bag. GA4 params are
flattened to primitives by primitivesOnly before dispatch.

Effectful, never throws: a no-op before [init](../../index/classes/Analytics#init), while `disabled` and
without the visitor's consent (a `debug` log still fires first). Otherwise
forwards to `posthog.capture` and pushes a gtag `event` command onto
`window.dataLayer`. While a provider is still starting (the `posthog-js`
import in flight, or GA4's `js`/`config` not yet queued) the call is
buffered for that provider — at most [MAX\_BUFFERED\_EVENTS](../../index/variables/MAX_BUFFERED_EVENTS), oldest
dropped first — and replayed in order once it is ready; [reset](../../index/functions/reset),
[denyConsent](../../index/functions/denyConsent) and a failed PostHog import discard it.

#### Type Parameters

##### E

`E` *extends* `string`

The event name, narrowed to a registered key when one exists.

#### Parameters

##### event

`E`

The event name.

##### args

...[`TrackArgs`](../../index/type-aliases/TrackArgs)\<`E`\>

The event payload, shaped by [TrackArgs](../../index/type-aliases/TrackArgs).

#### Returns

`void`

#### Example

```ts
analytics.track("cta_clicked", { id: "hero" });
```
