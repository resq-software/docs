# Function: rateOfTurnDegPerSec()

> **rateOfTurnDegPerSec**(`fromHeadingDeg`, `toHeadingDeg`, `elapsedS`): `number` \| `undefined`

Defined in: [derived.ts:245](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L245)

Rate of turn between two heading observations.

## Parameters

### fromHeadingDeg

`number` \| `undefined`

Earlier heading, degrees true.

### toHeadingDeg

`number` \| `undefined`

Later heading, degrees true.

### elapsedS

`number` \| `undefined`

Interval between the two observations, seconds. Must be positive.

## Returns

`number` \| `undefined`

Degrees per second, positive to starboard. Takes the short way round, so a
  sweep through north reads as a small turn rather than a 359° one. `undefined` if any
  input is missing, non-finite, or the interval is not positive.
