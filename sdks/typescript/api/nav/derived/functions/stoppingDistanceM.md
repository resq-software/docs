# Function: stoppingDistanceM()

> **stoppingDistanceM**(`input`): `number` \| `undefined`

Defined in: [derived.ts:174](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L174)

Distance to a full stop, decomposed rather than lumped.

The reaction term matters as much as the braking term: sensing, filtering, planning,
link and actuator delay all land in `latencyS`, and at speed they dominate. Reliable
perception range must exceed this number, which is why it is displayed rather than
assumed.

## Parameters

### input

`Readonly`\<[`StoppingDistanceInput`](../interfaces/StoppingDistanceInput)\>

## Returns

`number` \| `undefined`

Stopping distance in metres, or `undefined` if any input is non-finite, speed
  or latency is negative, margin is negative, or braking deceleration is not positive.
