# Function: useAssetPositions()

> **useAssetPositions**(): [`AssetPositions`](../interfaces/AssetPositions)

Defined in: [use-asset-positions.ts:50](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/use-asset-positions.ts#L50)

Track the latest position of every asset seen on the telemetry socket.

## Returns

[`AssetPositions`](../interfaces/AssetPositions)

## Example

```tsx
const { assets } = useAssetPositions();
return <TelemetryMap>{assets.map((a) => <AssetMarker key={a.id} asset={a} />)}</TelemetryMap>;
```
