# Function: boundLandings()

> **boundLandings**(`landings`): readonly [`PendingLanding`](../interfaces/PendingLanding)[]

Defined in: [memoize-async/expiry-ledger.ts:159](https://github.com/resq-software/npm/blob/@resq-systems/decorators@0.5.2/packages/decorators/src/memoize-async/expiry-ledger.ts#L159)

At most MAX_PENDING_LANDINGS landings: past it the two oldest are merged into one
that expires as early and may land as late as either, which only refuses more.

## Parameters

### landings

readonly [`PendingLanding`](../interfaces/PendingLanding)[]

## Returns

readonly [`PendingLanding`](../interfaces/PendingLanding)[]
