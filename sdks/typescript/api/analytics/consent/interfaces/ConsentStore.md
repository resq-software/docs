# Interface: ConsentStore

Defined in: [consent.ts:54](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L54)

Where the decision is persisted. The default is [localStorageConsentStore](../variables/localStorageConsentStore);
pass another to Analytics to keep the choice somewhere else (a
server-side preference, a consent-management platform).

## Methods

### read()

> **read**(): [`ConsentState`](../type-aliases/ConsentState)

Defined in: [consent.ts:56](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L56)

The stored state, or `"unset"` when nothing valid is stored. Must not throw.

#### Returns

[`ConsentState`](../type-aliases/ConsentState)

***

### write()

> **write**(`decision`): `void`

Defined in: [consent.ts:58](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L58)

Persist a decision. Must not throw.

#### Parameters

##### decision

[`ConsentDecision`](../type-aliases/ConsentDecision)

#### Returns

`void`
