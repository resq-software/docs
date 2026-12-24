# Class: Analytics

Defined in: [index.ts:358](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L358)

Unified analytics facade over PostHog and GA4. A single shared instance
([analytics](../variables/analytics)) is initialised once via [Analytics.init](#init); every
method is a no-op until then, while `disabled`, and until the visitor has
accepted analytics, so call sites never need their own guards.

Consent comes first. `init` only records the configuration; the providers
boot when the visitor accepts ([Analytics.grantConsent](#grantconsent)) or when an
earlier acceptance is already stored. Before that no script is injected,
`posthog-js` is not imported and nothing is sent.

PostHog is imported lazily on boot so non-analytics page loads pay nothing,
and every event fans out to whichever providers are configured.

## Example

```ts
const a = new Analytics();
await a.init({ posthog: { key: "phc_…" } }); // loads nothing yet
await a.grantConsent(); // the visitor clicked "Accept"
a.track("cta_clicked", { id: "hero" });
```

## Constructors

### Constructor

> **new Analytics**(`options?`): `Analytics`

Defined in: [index.ts:387](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L387)

#### Parameters

##### options?

[`AnalyticsOptions`](../interfaces/AnalyticsOptions) = `{}`

Where to keep the consent decision; defaults to `localStorage`.

#### Returns

`Analytics`

## Accessors

### config

#### Get Signature

> **get** **config**(): `Readonly`\<[`AnalyticsConfig`](../interfaces/AnalyticsConfig)\> \| `null`

Defined in: [index.ts:392](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L392)

The active configuration, or `null` before init / after [reset](../functions/reset).

##### Returns

`Readonly`\<[`AnalyticsConfig`](../interfaces/AnalyticsConfig)\> \| `null`

***

### consent

#### Get Signature

> **get** **consent**(): [`ConsentState`](../../consent/type-aliases/ConsentState)

Defined in: [index.ts:409](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L409)

The visitor's consent state: `"granted"`, `"denied"`, or `"unset"` when
they have not chosen yet. Read from the consent store on first access.

##### Returns

[`ConsentState`](../../consent/type-aliases/ConsentState)

***

### posthog

#### Get Signature

> **get** **posthog**(): `PostHog` \| `null`

Defined in: [index.ts:401](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L401)

The lazily-loaded PostHog client, or `null` until PostHog init resolves.
Exposed for advanced features (feature flags, group identify) not on this
facade.

##### Returns

`PostHog` \| `null`

## Methods

### denyConsent()

> **denyConsent**(): `void`

Defined in: [index.ts:477](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L477)

The visitor declined or withdrew consent: store the decision and stop
collection. Providers that never loaded stay unloaded. Providers that did
load are switched off for the rest of the page — PostHog is opted out
(which also clears its stored identifiers) and GA4 is disabled with its
`_ga` cookies deleted.

#### Returns

`void`

***

### grantConsent()

> **grantConsent**(): `Promise`\<`void`\>

Defined in: [index.ts:459](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L459)

The visitor accepted analytics: store the decision and boot the configured
providers (or re-enable them after an earlier withdrawal on this page).
Before [init](#init) it only stores the decision; `init` then boots.

#### Returns

`Promise`\<`void`\>

The boot promise, with the same rejection conditions as [init](#init).

***

### identify()

> **identify**(`userId`, `traits?`): `void`

Defined in: [index.ts:859](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L859)

Bind a stable identity to the current session across both providers. Call
on sign-in; GA4 traits are flattened to primitives and the `user_id` is set
on the measurement config.

Effectful, never throws: a no-op before [init](#init), while `disabled` and
without the visitor's consent (a `debug` log still fires first). Otherwise
calls `posthog.identify` and emits gtag `set`/`config` commands on
`window.dataLayer`. Buffered while a provider is still starting, exactly as
[track](../functions/track) describes.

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

### init()

> **init**(`config`): `Promise`\<`void`\>

Defined in: [index.ts:445](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L445)

Record the configuration and, if the visitor has already accepted
analytics, boot the configured providers.

Idempotent and not cancellable by the caller: the first call wins and every later call
returns the *same* cached promise — the second call's `config` is ignored,
so a double-mount never re-inits PostHog / GA4. Concurrent calls are safe
for this reason; there is no `AbortSignal`.

Without stored consent it only records the config and resolves with no
effects: no script, no SDK import, no request. [grantConsent](../functions/grantConsent) boots
the providers later.

Boot effects (browser only, when not `disabled`, after consent):
dynamically imports `posthog-js`, calls `posthog.init`, injects the gtag.js
`<script>` into `document.head`, defines `window.gtag` as Google's snippet
does (unless the page already has one) and queues commands through it onto
`window.dataLayer`, and stores the PostHog client on this instance. PostHog
and GA4 start independently: GA4 does not wait for the `posthog-js` import,
and a failed import does not stop GA4. On the
server or when `config.disabled` is set it resolves immediately with no
effects.

#### Parameters

##### config

[`AnalyticsConfig`](../interfaces/AnalyticsConfig)

PostHog/GA4 credentials plus cross-subdomain and debug flags.

#### Returns

`Promise`\<`void`\>

A promise that resolves once provider bootstrapping (if any) has
  settled. It **rejects** if the `posthog-js` dynamic import fails (e.g. a
  chunk load error), `posthog.init` throws, or GA4 start-up throws (e.g. a
  page-defined `window.gtag` that throws); the providers start independently,
  so one failing never stops the other. Because the promise is cached, a
  failed init is never retried — every later call re-returns the rejection.

***

### onConsentChange()

> **onConsentChange**(`listener`): () =&gt; `void`

Defined in: [index.ts:496](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L496)

Subscribe to consent changes (e.g. to hide a banner once the visitor has
chosen).

#### Parameters

##### listener

[`ConsentListener`](../type-aliases/ConsentListener)

Called with the new state after every decision.

#### Returns

A function that removes the listener.

() =&gt; `void`

***

### pageview()

> **pageview**(`url?`): `void`

Defined in: [index.ts:930](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L930)

Manually emit a pageview. Most consumers do **not** need to call this:
PostHog's `capture_pageview: "history_change"` (set in init) auto-captures
SPA navigation, and GA4's Enhanced Measurement (UI default) does the same
for gtag.js. Only call manually if you've disabled both auto-captures, or
for first-paint pageviews before init has resolved.

Effectful, never throws: a no-op before [init](#init), while `disabled` and
without the visitor's consent (no `debug` log here, unlike
`track`/`identify`). Otherwise emits a PostHog `$pageview` and a gtag
`page_view` event. Buffered while a provider is still starting, exactly as
[track](../functions/track) describes.

#### Parameters

##### url?

`string`

Explicit page URL; defaults to the current location.

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: [index.ts:893](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L893)

Clear the bound identity and tear down local state. Call on sign-out: it
clears GA4's `user_id`, resets PostHog, and drops the cached config so a
later [init](#init) can boot cleanly.

Effectful, never throws, and idempotent: it runs regardless of the
`disabled` flag, and mutates instance state (`config`, `posthog`, and the
cached init and boot promises all reset to `null`). Calling it on an
uninitialised instance is a harmless no-op. The visitor's consent decision
is kept: signing out is not a privacy choice.

A boot still in flight (awaiting the `posthog-js` import) is cancelled: when
it resumes it sees that the instance was reset and returns without calling
`posthog.init`, storing a client, or starting GA4. The promise it returned
to its caller still resolves normally. Calls buffered for a provider that was
still starting are discarded, never replayed.

#### Returns

`void`

***

### track()

> **track**\<`E`\>(`event`, ...`args`): `void`

Defined in: [index.ts:831](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/index.ts#L831)

Emit an event to every configured provider. Registered events (via
[AnalyticsEvents](../interfaces/AnalyticsEvents) augmentation) get a typed, sometimes-required
payload; ad-hoc names accept an optional free-form bag. GA4 params are
flattened to primitives by primitivesOnly before dispatch.

Effectful, never throws: a no-op before [init](#init), while `disabled` and
without the visitor's consent (a `debug` log still fires first). Otherwise
forwards to `posthog.capture` and pushes a gtag `event` command onto
`window.dataLayer`. While a provider is still starting (the `posthog-js`
import in flight, or GA4's `js`/`config` not yet queued) the call is
buffered for that provider — at most [MAX\_BUFFERED\_EVENTS](../variables/MAX_BUFFERED_EVENTS), oldest
dropped first — and replayed in order once it is ready; [reset](../functions/reset),
[denyConsent](../functions/denyConsent) and a failed PostHog import discard it.

#### Type Parameters

##### E

`E` *extends* `string`

The event name, narrowed to a registered key when one exists.

#### Parameters

##### event

`E`

The event name.

##### args

...[`TrackArgs`](../type-aliases/TrackArgs)\<`E`\>

The event payload, shaped by [TrackArgs](../type-aliases/TrackArgs).

#### Returns

`void`

#### Example

```ts
analytics.track("cta_clicked", { id: "hero" });
```
