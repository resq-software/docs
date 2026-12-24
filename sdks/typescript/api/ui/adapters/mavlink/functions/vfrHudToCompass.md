# Function: vfrHudToCompass()

> **vfrHudToCompass**(`hud`): `Pick`\<[`CompassRoseProps`](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps), `"heading"` \| `"speed"`\>

Defined in: [packages/ui/src/adapters/mavlink.ts:150](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L150)

`VFR_HUD` → [CompassRoseProps](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps). Ground speed is metres per second on the
wire and knots on the instrument.

MAVLink reports no course over ground here, so `course` is left to the caller
— typically from `GLOBAL_POSITION_INT`. Without it the rose shows heading
only, which is honest: there is no drift information to display.

## Parameters

### hud

`Readonly`\<[`MavlinkVfrHud`](../interfaces/MavlinkVfrHud)\>

## Returns

`Pick`\<[`CompassRoseProps`](../../../components/compass-rose/compass-rose/interfaces/CompassRoseProps), `"heading"` \| `"speed"`\>
