# Function: crossTrackNm()

> **crossTrackNm**(`legStart`, `legEnd`, `position`): `number` \| `undefined`

Defined in: [derived.ts:274](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/derived.ts#L274)

Signed cross-track error against a declared leg.

Describes where the vehicle is relative to the intended track. It deliberately stops
there: converting an error into a correction is a guidance law, and guidance laws emit
commands, which this package does not.

## Parameters

### legStart

`Readonly`\<[`LatLon`](../../geo/interfaces/LatLon)\>

Leg origin.

### legEnd

`Readonly`\<[`LatLon`](../../geo/interfaces/LatLon)\>

Leg destination.

### position

`Readonly`\<[`LatLon`](../../geo/interfaces/LatLon)\>

Current position.

## Returns

`number` \| `undefined`

Nautical miles, positive when the vehicle lies to **starboard** of the track.
  `undefined` if any of the three positions is outside the valid coordinate range or
  the leg has zero length.
