# Interface: UseConsentReturn

Defined in: [react/index.ts:156](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L156)

Return type of [useConsent](../functions/useConsent).

## Extended by

- [`UseConsentBannerReturn`](./UseConsentBannerReturn)

## Properties

### accept

> **accept**: () =&gt; `void`

Defined in: [react/index.ts:160](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L160)

The visitor accepted: store it and boot the configured providers.

#### Returns

`void`

***

### consent

> **consent**: [`ConsentState`](../../consent/type-aliases/ConsentState)

Defined in: [react/index.ts:158](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L158)

The visitor's decision, or `"unset"` before they choose (and during SSR).

***

### decline

> **decline**: () =&gt; `void`

Defined in: [react/index.ts:162](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/react/index.ts#L162)

The visitor declined or withdrew: store it and switch analytics off.

#### Returns

`void`
