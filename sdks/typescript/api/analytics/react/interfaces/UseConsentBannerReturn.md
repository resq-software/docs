# Interface: UseConsentBannerReturn

Defined in: [react/index.ts:213](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L213)

Return type of [useConsentBanner](../functions/useConsentBanner).

## Extends

- [`UseConsentReturn`](./UseConsentReturn)

## Properties

### accept

> **accept**: () =&gt; `void`

Defined in: [react/index.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L160)

The visitor accepted: store it and boot the configured providers.

#### Returns

`void`

#### Inherited from

[`UseConsentReturn`](./UseConsentReturn).[`accept`](./UseConsentReturn#accept)

***

### close

> **close**: () =&gt; `void`

Defined in: [react/index.ts:221](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L221)

Hide a reopened banner without changing the stored choice.

#### Returns

`void`

***

### consent

> **consent**: [`ConsentState`](../../consent/type-aliases/ConsentState)

Defined in: [react/index.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L158)

The visitor's decision, or `"unset"` before they choose (and during SSR).

#### Inherited from

[`UseConsentReturn`](./UseConsentReturn).[`consent`](./UseConsentReturn#consent)

***

### decline

> **decline**: () =&gt; `void`

Defined in: [react/index.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L162)

The visitor declined or withdrew: store it and switch analytics off.

#### Returns

`void`

#### Inherited from

[`UseConsentReturn`](./UseConsentReturn).[`decline`](./UseConsentReturn#decline)

***

### open

> **open**: `boolean`

Defined in: [react/index.ts:219](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L219)

Whether to render the banner: the visitor has not chosen yet, or asked to
change their choice via [openPrivacySettings](../functions/openPrivacySettings). Always `false` during
server rendering and the first client render, so hydration matches.
