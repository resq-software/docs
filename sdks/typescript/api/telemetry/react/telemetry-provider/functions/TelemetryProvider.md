# Function: TelemetryProvider()

> **TelemetryProvider**(`__namedParameters`): `Element`

Defined in: [react/telemetry-provider.tsx:59](https://github.com/resq-software/npm/blob/@resq-systems/telemetry@0.5.0/packages/telemetry/src/react/telemetry-provider.tsx#L59)

Provide a single reconnecting telemetry socket to the subtree.

## Parameters

### \_\_namedParameters

`Readonly`\<[`TelemetryProviderProps`](../interfaces/TelemetryProviderProps)\>

## Returns

`Element`

## Example

```tsx
<TelemetryProvider url="wss://host/fleet/ws">
  <FleetMap />
</TelemetryProvider>
```
