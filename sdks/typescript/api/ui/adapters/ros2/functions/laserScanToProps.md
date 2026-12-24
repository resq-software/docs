# Function: laserScanToProps()

> **laserScanToProps**(`scan`): `Pick`\<[`LidarScanProps`](../../../components/lidar-scan/lidar-scan/interfaces/LidarScanProps), `"ranges"` \| `"angleMin"` \| `"angleIncrement"` \| `"rangeMin"` \| `"rangeMax"`\>

Defined in: [packages/ui/src/adapters/ros2.ts:127](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/ros2.ts#L127)

`sensor_msgs/LaserScan` → [LidarScanProps](../../../components/lidar-scan/lidar-scan/interfaces/LidarScanProps).

## Parameters

### scan

`Readonly`\<[`Ros2LaserScan`](../interfaces/Ros2LaserScan)\>

## Returns

`Pick`\<[`LidarScanProps`](../../../components/lidar-scan/lidar-scan/interfaces/LidarScanProps), `"ranges"` \| `"angleMin"` \| `"angleIncrement"` \| `"rangeMin"` \| `"rangeMax"`\>

## Example

```tsx
<LidarScan {...laserScanToProps(msg)} warnRange={0.8} />
```
