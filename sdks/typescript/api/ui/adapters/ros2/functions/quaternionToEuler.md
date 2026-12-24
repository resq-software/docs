# Function: quaternionToEuler()

> **quaternionToEuler**(`q`): [`EulerAngles`](../interfaces/EulerAngles)

Defined in: [packages/ui/src/adapters/ros2.ts:183](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L183)

Quaternion → intrinsic Z-Y-X Euler angles in radians. Pitch is clamped before
`asin` so a slightly non-unit quaternion cannot produce `NaN`.

## Parameters

### q

`Readonly`\<[`Ros2Quaternion`](../interfaces/Ros2Quaternion)\>

## Returns

[`EulerAngles`](../interfaces/EulerAngles)
