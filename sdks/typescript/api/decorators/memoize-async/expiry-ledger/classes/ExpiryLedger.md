# Class: ExpiryLedger

Defined in: [memoize-async/expiry-ledger.ts:264](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L264)

Expiry bookkeeping for one memoized function with a TTL: one record per key with a
write of ours on record, freed once that write's eviction is confirmed.

Memory: on the normal path a record lives from its write's claim until its
`delete` succeeds (the TTL plus one round trip), and the next write of the key
replaces it. Only failures keep records longer: until a second sweep after a failed
`set`, or until the key is written again after the eviction was given up. At most
`maxAbandonedKeys` given-up records are kept; older given-up keys, and keys whose
second sweep has run, live on only in an 8 KiB filter of refused keys. A `delete`
that never settles counts as failed after `deleteTimeoutMs`, so it cannot pin a
record either. A record also lists the rejected `set`s of its key that may still
land, pruned as their windows close and never more than MAX_PENDING_LANDINGS.

Timers: TTL evictions keep the process alive, as they always have; retries and
second sweeps don't.

## Constructors

### Constructor

> **new ExpiryLedger**(`cache`, `ttl`, `policy`): `ExpiryLedger`

Defined in: [memoize-async/expiry-ledger.ts:288](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L288)

#### Parameters

##### cache

`Deleter` \| `undefined`

The memoizer's cache, or `undefined` when it caches nothing.

##### ttl

`number`

The TTL in ms; already checked to be finite.

##### policy

[`EvictionPolicy`](../interfaces/EvictionPolicy)

Retry, sweep and ordering timings.

#### Returns

`ExpiryLedger`

## Methods

### claim()

> **claim**(`key`): [`Claim`](../interfaces/Claim)

Defined in: [memoize-async/expiry-ledger.ts:321](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L321)

Claim `key` for a new write before its `set` is awaited, so an eviction of an
earlier write that falls due meanwhile is already stale. The serving deadline is
never later than the earlier write's (already past for a refused key): if this
`set` fails without landing, the store may still hold that older entry.

#### Parameters

##### key

`string`

#### Returns

[`Claim`](../interfaces/Claim)

***

### readDeadline()

> **readDeadline**(`key`): `number`

Defined in: [memoize-async/expiry-ledger.ts:304](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L304)

Until when a cache hit for `key` may be served: the latest write of ours's serving
deadline; with no write on record, never if the key is refused and always
otherwise. Taken *before* the `get`: a `get` can read the store before an eviction
and return after it has freed the record, and must still be judged by that
record's deadline. Nothing can extend the deadline while the `get` is in flight,
because a write of the key only starts after its read (same-key calls share one
promise). It holds whether or not any `delete` or `set` succeeded, and however
late the eviction timer runs.

#### Parameters

##### key

`string`

#### Returns

`number`

***

### servable()

> **servable**(`key`): `boolean`

Defined in: [memoize-async/expiry-ledger.ts:311](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L311)

Whether a cache hit for `key` read now may be served; see [readDeadline](#readdeadline).

#### Parameters

##### key

`string`

#### Returns

`boolean`

***

### settle()

> **settle**(`key`, `claim`, `stored`, `issuedAt`): `void`

Defined in: [memoize-async/expiry-ledger.ts:353](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L353)

Record how the claimed write's `set` settled and schedule its eviction one TTL
later, either way.

A resolved `set` replaced whatever the store held, so the serving deadline is
when the `set` was issued plus the TTL, except that an earlier rejected `set`
that may still land on top of it caps the deadline at the moment its own value
expires. A rejected `set` keeps the claimed deadline (the store may still hold
the previous entry), owes a second sweep, and is recorded as a pending landing.

#### Parameters

##### key

`string`

##### claim

[`Claim`](../interfaces/Claim)

##### stored

`boolean`

##### issuedAt

`number`

`Date.now()` just before the `set` was issued: after the claim's
wait, so time spent waiting for an earlier delete does not age the new entry.

#### Returns

`void`
