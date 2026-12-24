# Function: TelemetryChart()

> **TelemetryChart**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/telemetry-chart/telemetry-chart.tsx:542](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/telemetry-chart/telemetry-chart.tsx#L542)

A dropout-aware time series with a readable figure.

## Parameters

### \_\_namedParameters

`Readonly`\<[`TelemetryChartProps`](../interfaces/TelemetryChartProps)\>

## Returns

`Element`

## Examples

```tsx
<TelemetryChart
  bands={[{ from: 46, severity: "critical" }]}
  max={52}
  name="Pack voltage"
  samples={window}
  unit="volts"
/>
```

**A window that shows its own silence**

```tsx
<TelemetryChart name="Pack voltage" now={clock} samples={window} windowMs={120_000} />
```
