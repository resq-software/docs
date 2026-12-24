# Function: signalKToCompass()

> **signalKToCompass**(`paths`): `Pick`\<[`CompassRoseProps`](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps), `"heading"` \| `"course"` \| `"speed"`\>

Defined in: [packages/ui/src/adapters/signalk.ts:153](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/signalk.ts#L153)

Accumulated paths → [CompassRoseProps](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps).

Only `headingTrue` is read; magnetic heading is a different datum and
substituting it silently would put a quiet error into the drift readout.

## Parameters

### paths

[`SignalKPaths`](../type-aliases/SignalKPaths)

## Returns

`Pick`\<[`CompassRoseProps`](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps), `"heading"` \| `"course"` \| `"speed"`\>
