# Function: odometryToPose()

> **odometryToPose**(`odom`): [`GridPose`](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose)

Defined in: [packages/ui/src/adapters/ros2.ts:217](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L217)

`nav_msgs/Odometry` → [GridPose](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose). `theta` stays in radians because that
is what `OccupancyGrid` expects.

## Parameters

### odom

`Readonly`\<[`Ros2Odometry`](../interfaces/Ros2Odometry)\>

## Returns

[`GridPose`](../../../components/occupancy-grid/occupancy-grid/interfaces/GridPose)
