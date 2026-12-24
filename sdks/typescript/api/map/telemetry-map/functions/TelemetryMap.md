# Function: TelemetryMap()

> **TelemetryMap**(`__namedParameters`): `Element`

Defined in: [telemetry-map.tsx:65](https://github.com/resq-software/npm/blob/@resq-systems/map@4.0.1/packages/map/src/telemetry-map.tsx#L65)

Dark telemetry basemap shell.

## Parameters

### \_\_namedParameters

`Readonly`\<[`TelemetryMapProps`](../interfaces/TelemetryMapProps)\>

## Returns

`Element`

## Example

```tsx
<div style={{ position: "relative", height: 480 }}>
  <TelemetryMap initialViewState={{ longitude: -98.5, latitude: 39.8, zoom: 3.6 }}>
    <AssetMarker asset={asset} />
  </TelemetryMap>
</div>
```
