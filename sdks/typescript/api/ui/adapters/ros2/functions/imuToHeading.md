# Function: imuToHeading()

> **imuToHeading**(`imu`): `number`

Defined in: [packages/ui/src/adapters/ros2.ts:208](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L208)

`sensor_msgs/Imu` → yaw in degrees, wrapped to `[0, 360)`, measured
**counter-clockwise** from the map's +x axis (REP-103), exactly as ROS
reports it. This is not a compass heading: `CompassRose.heading` is
clockwise-positive, so convert with `(360 - yaw) % 360` (or `90 - yaw` in an
ENU frame) before feeding it to a compass. Non-finite quaternions yield `NaN`.

## Parameters

### imu

`Readonly`\<[`Ros2Imu`](../interfaces/Ros2Imu)\>

## Returns

`number`
