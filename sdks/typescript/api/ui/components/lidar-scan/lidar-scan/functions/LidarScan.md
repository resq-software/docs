# Function: LidarScan()

> **LidarScan**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/lidar-scan/lidar-scan.tsx:333](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/lidar-scan/lidar-scan.tsx#L333)

Planar lidar / laser-scan plot with obstacle proximity highlighting.

## Parameters

### \_\_namedParameters

`Readonly`\<[`LidarScanProps`](../interfaces/LidarScanProps)\>

## Returns

`Element`

## Example

```tsx
<LidarScan ranges={scan.ranges} angleMin={scan.angle_min} rangeMax={12} className="size-64" />
```
