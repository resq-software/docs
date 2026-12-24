# Function: turnRadiusM()

> **turnRadiusM**(`speedMs`, `rateOfTurnDegPerSec`): `number` \| `undefined`

Defined in: [derived.ts:223](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L223)

Instantaneous turn radius from speed and rate of turn.

## Parameters

### speedMs

`number` \| `undefined`

Speed over ground, metres per second.

### rateOfTurnDegPerSec

`number` \| `undefined`

Yaw rate, degrees per second.

## Returns

`number` \| `undefined`

Radius in metres (always positive), or `undefined` when the vehicle is
  effectively straight-running — the radius diverges there, and a very large number is
  more misleading than an absent one.
