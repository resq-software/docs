# Function: attitudeToTilt()

> **attitudeToTilt**(`attitude`): `Pick`\<[`TiltIndicatorProps`](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps), `"roll"` \| `"pitch"`\>

Defined in: [packages/ui/src/adapters/mavlink.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L127)

`ATTITUDE` → [TiltIndicatorProps](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps) roll and pitch, in degrees.

## Parameters

### attitude

`Readonly`\<[`MavlinkAttitude`](../interfaces/MavlinkAttitude)\>

## Returns

`Pick`\<[`TiltIndicatorProps`](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps), `"roll"` \| `"pitch"`\>
