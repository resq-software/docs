# Function: enduranceHours()

> **enduranceHours**(`usableWh`, `averageW`): `number` \| `undefined`

Defined in: [derived.ts:203](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L203)

Remaining endurance from measured draw.

Takes usable energy, not nameplate capacity — the caller declares what fraction of the
pack it is willing to spend, because reserve policy is an operational decision this
package has no basis to make.

## Parameters

### usableWh

`number` \| `undefined`

Energy the caller declares as usable, watt-hours.

### averageW

`number` \| `undefined`

Measured average power draw, watts.

## Returns

`number` \| `undefined`

Hours remaining, or `undefined` if either input is missing, non-finite,
  negative, or the draw is zero — infinite endurance is not a useful readout.
