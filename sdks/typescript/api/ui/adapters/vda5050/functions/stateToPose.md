# Function: stateToPose()

> **stateToPose**(`state`): [`GridPose`](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose) \| `null`

Defined in: [packages/ui/src/adapters/vda5050.ts:163](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/vda5050.ts#L163)

`State` → [GridPose](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose), or `null` when the AGV reports its localisation as
uninitialised or its position is unusable.

## Parameters

### state

`Readonly`\<[`Vda5050State`](../interfaces/Vda5050State)\>

## Returns

[`GridPose`](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose) \| `null`
