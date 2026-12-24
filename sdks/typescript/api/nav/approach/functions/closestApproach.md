# Function: closestApproach()

> **closestApproach**(`offset`, `relativeVelocity`): [`ApproachGeometry`](../interfaces/ApproachGeometry) \| `null`

Defined in: [approach.ts:93](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/approach.ts#L93)

Solve the closest point of approach for a relative position and relative velocity.

## Parameters

### offset

`Readonly`\<[`LocalOffset`](../../geo/interfaces/LocalOffset)\>

Contact position relative to the observer, east/north in nautical miles.

### relativeVelocity

`Readonly`\<[`LocalOffset`](../../geo/interfaces/LocalOffset)\>

Contact velocity relative to the observer, east/north in knots.

## Returns

[`ApproachGeometry`](../interfaces/ApproachGeometry) \| `null`

The approach geometry, or `null` when either vector is not finite, or when the
  geometry overflows to a non-finite value (squared speed, range, time or distance of
  closest approach). A solution computed from a guessed course is worse than no
  solution at all, so callers that cannot supply real motion should not fabricate one.
