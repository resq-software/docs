# Variable: localStorageConsentStore

> `const` **localStorageConsentStore**: [`ConsentStore`](../interfaces/ConsentStore)

Defined in: [consent.ts:78](https://github.com/resq-software/npm/blob/@resq-systems/analytics@3.2.0/packages/analytics/src/consent.ts#L78)

The default [ConsentStore](../interfaces/ConsentStore): `localStorage` under [CONSENT\_STORAGE\_KEY](./CONSENT_STORAGE_KEY).
Reads and writes never throw; with no usable storage it reads `"unset"` and
drops writes.
