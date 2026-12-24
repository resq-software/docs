# Function: AssetMarker()

> **AssetMarker**(`__namedParameters`): `Element`

Defined in: [asset-marker.tsx:106](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/asset-marker.tsx#L106)

Place an asset on the map.

## Parameters

### \_\_namedParameters

`Readonly`\<[`AssetMarkerProps`](../interfaces/AssetMarkerProps)\>

## Returns

`Element`

## Example

```tsx
<AssetMarker asset={asset} onSelect={setSelected} />
// richer: <AssetMarker asset={asset}><HeadingIndicator heading={asset.heading} className="size-10" /></AssetMarker>
```
