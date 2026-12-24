# Function: OccupancyGrid()

> **OccupancyGrid**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/occupancy-grid/occupancy-grid.tsx:336](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/occupancy-grid/occupancy-grid.tsx#L336)

SLAM / costmap mini-map with vehicle pose and planned path.

## Parameters

### \_\_namedParameters

`Readonly`\<[`OccupancyGridProps`](../interfaces/OccupancyGridProps)\>

## Returns

`Element`

## Example

```tsx
<OccupancyGrid
  cells={map.data}
  width={map.info.width}
  height={map.info.height}
  resolution={map.info.resolution}
  pose={{ x: 1.2, y: 3.4, theta: Math.PI / 2 }}
  className="size-64"
/>
```
