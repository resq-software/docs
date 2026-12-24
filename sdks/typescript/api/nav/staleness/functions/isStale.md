# Function: isStale()

> **isStale**(`timestamp`, `now`, `maxAgeMs?`, `maxSkewMs?`): `boolean`

Defined in: [staleness.ts:73](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/staleness.ts#L73)

Whether a reading is too old to trust.

A missing or non-finite timestamp counts as stale: an unknown age is not a
young one, and silently treating it as fresh is the exact failure this guards
against.

Future timestamps are bounded in the same spirit. Modest skew is tolerated,
because a vehicle clock a little ahead of the console is normal; but beyond
[DEFAULT\_MAX\_SKEW\_MS](../variables/DEFAULT_MAX_SKEW_MS) the timestamp is disbelieved rather than trusted,
since an unbounded allowance would let a badly-set clock keep frozen data
fresh indefinitely.

## Parameters

### timestamp

`number` \| `undefined`

When the reading was taken, in epoch milliseconds.

### now

`number`

Current time in epoch milliseconds, from the caller's clock.

### maxAgeMs?

`number` = `DEFAULT_MAX_AGE_MS`

Maximum trusted age. Defaults to [DEFAULT\_MAX\_AGE\_MS](../variables/DEFAULT_MAX_AGE_MS).

### maxSkewMs?

`number` = `DEFAULT_MAX_SKEW_MS`

Maximum tolerated future skew. Defaults to [DEFAULT\_MAX\_SKEW\_MS](../variables/DEFAULT_MAX_SKEW_MS).

## Returns

`boolean`

## Example

```tsx
<DepthGauge {...depth} stale={isStale(frame.receivedAt, now)} />
```
