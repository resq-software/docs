# Function: latestTimestamp()

> **latestTimestamp**(`delta`): `number` \| `undefined`

Defined in: [packages/ui/src/adapters/signalk.ts:126](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/signalk.ts#L126)

Newest update timestamp in a delta, as epoch milliseconds.

Earlier revisions of this module ignored `timestamp` outright and left
staleness entirely to the caller. That was half an answer: the caller had no
supported way to *get* the observation time out of a delta. Pair this with
`isStale` to drive an instrument's `stale` prop.

## Parameters

### delta

`Readonly`\<[`SignalKDelta`](../interfaces/SignalKDelta)\>

## Returns

`number` \| `undefined`
