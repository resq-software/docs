# Interface: PendingLanding

Defined in: [memoize-async/expiry-ledger.ts:129](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L129)

A rejected `set` whose write may still reach the store. It is assumed to land, if
ever, within `lateWriteSweepMs` of its rejection; the second sweep, that long after
its eviction, removes it from the store even if it lands later.

## Properties

### freshUntil

> `readonly` **freshUntil**: `number`

Defined in: [memoize-async/expiry-ledger.ts:131](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L131)

When its `set` was issued plus the TTL: from then on the value it would land is expired.

***

### landsBy

> `readonly` **landsBy**: `number`

Defined in: [memoize-async/expiry-ledger.ts:133](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L133)

Its rejection plus `lateWriteSweepMs`: it lands before then or never.
