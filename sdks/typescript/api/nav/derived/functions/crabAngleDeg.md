# Function: crabAngleDeg()

> **crabAngleDeg**(`headingTrueDeg`, `courseOverGroundDeg`): `number` \| `undefined`

Defined in: [derived.ts:98](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L98)

The angle between where the bow points and where the vehicle actually travels.

On the water this divergence *is* the current, which is why it is worth a dedicated
readout rather than leaving the operator to subtract two gauges by eye. On a rover it
is sideslip.

## Parameters

### headingTrueDeg

`number` \| `undefined`

Bow direction, degrees true.

### courseOverGroundDeg

`number` \| `undefined`

Direction of travel over ground, degrees true.

## Returns

`number` \| `undefined`

Signed crab angle in `(-180, 180]` degrees, positive when the track lies to
  starboard of the bow. `undefined` if either input is missing or non-finite.
