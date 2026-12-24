# Function: occupancyGridToProps()

> **occupancyGridToProps**(`grid`): `Pick`\<[`OccupancyGridProps`](../../../components/occupancy-grid/occupancy-grid/interfaces/OccupancyGridProps), `"cells"` \| `"width"` \| `"height"` \| `"resolution"` \| `"origin"`\>

Defined in: [packages/ui/src/adapters/ros2.ts:144](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L144)

`nav_msgs/OccupancyGrid` → [OccupancyGridProps](../../../components/occupancy-grid/occupancy-grid/interfaces/OccupancyGridProps). The grid's origin
position becomes the component's map-frame `origin`, so a pose in the same
frame lands in the right place.

## Parameters

### grid

`Readonly`\<[`Ros2OccupancyGrid`](../interfaces/Ros2OccupancyGrid)\>

## Returns

`Pick`\<[`OccupancyGridProps`](../../../components/occupancy-grid/occupancy-grid/interfaces/OccupancyGridProps), `"cells"` \| `"width"` \| `"height"` \| `"resolution"` \| `"origin"`\>
