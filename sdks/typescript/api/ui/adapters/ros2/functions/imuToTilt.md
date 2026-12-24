# Function: imuToTilt()

> **imuToTilt**(`imu`): `Pick`\<[`TiltIndicatorProps`](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps), `"roll"` \| `"pitch"`\>

Defined in: [packages/ui/src/adapters/ros2.ts:193](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L193)

`sensor_msgs/Imu` → [TiltIndicatorProps](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps) roll and pitch, in degrees.

## Parameters

### imu

`Readonly`\<[`Ros2Imu`](../interfaces/Ros2Imu)\>

## Returns

`Pick`\<[`TiltIndicatorProps`](../../../components/tilt-indicator/tilt-indicator/interfaces/TiltIndicatorProps), `"roll"` \| `"pitch"`\>
