# Function: WheelOdometer()

> **WheelOdometer**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/wheel-odometer/wheel-odometer.tsx:201](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/wheel-odometer/wheel-odometer.tsx#L201)

Per-wheel velocity and slip readout for a ground vehicle.

## Parameters

### \_\_namedParameters

`Readonly`\<[`WheelOdometerProps`](../interfaces/WheelOdometerProps)\>

## Returns

`Element`

## Example

```tsx
<WheelOdometer
  wheels={[
    { label: "FL", velocity: 1.2, commanded: 1.2 },
    { label: "RL", velocity: 0.3, commanded: 1.2 },
  ]}
  className="size-64"
/>
```
