# Function: BatteryGauge()

> **BatteryGauge**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/battery-gauge/battery-gauge.tsx:241](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/battery-gauge/battery-gauge.tsx#L241)

Battery pack gauge with state of charge and per-cell balance.

## Parameters

### \_\_namedParameters

`Readonly`\<[`BatteryGaugeProps`](../interfaces/BatteryGaugeProps)\>

## Returns

`Element`

## Example

```tsx
<BatteryGauge
  percentage={78}
  voltage={24.6}
  current={-12.4}
  cellVoltages={[4.11, 4.09, 4.12, 4.08]}
  className="size-64"
/>
```
