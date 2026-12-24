# Variable: DEFAULT\_EVICTION\_POLICY

> `const` **DEFAULT\_EVICTION\_POLICY**: [`EvictionPolicy`](../interfaces/EvictionPolicy)

Defined in: [memoize-async/expiry-ledger.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L73)

The production policy. Retries start at 250 ms, which outlasts a connection blip,
and back off to a 30 s cap, which notices a recovered store quickly without
hammering a dead one; jitter keeps many keys from retrying in lockstep. 20 attempts
span about seven minutes, enough for a typical failover. A `delete` still unsettled
after 10 s is treated as failed, so a hung connection is retried like a refused one.
Reads never depend on a retry succeeding (expired entries are refused regardless),
so retries only keep the store clean. A `set` that times out usually lands within
seconds if it lands at all, so a rejected write is taken to land within 30 s, and
the second sweep waits that long.
