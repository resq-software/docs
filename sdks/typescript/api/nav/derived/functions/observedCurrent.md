# Function: observedCurrent()

> **observedCurrent**(`ground`, `water`): [`Current`](../interfaces/Current) \| `undefined`

Defined in: [derived.ts:120](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L120)

The current implied by the difference between ground motion and motion through the water.

This is an *observation*, not a forecast: it says what the water was doing over the
interval both velocities describe, and nothing about what it will do next.

## Parameters

### ground

`Readonly`\<[`LocalOffset`](../../geo/interfaces/LocalOffset)\>

Velocity over ground, east/north, any consistent speed unit.

### water

`Readonly`\<[`LocalOffset`](../../geo/interfaces/LocalOffset)\>

Velocity through the water, east/north, same unit.

## Returns

[`Current`](../interfaces/Current) \| `undefined`

Drift in the input speed unit, and — only when the drift is non-zero — the set
  in degrees true, the direction the current flows toward. `undefined` if either
  velocity component is non-finite.
