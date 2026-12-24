# Function: AirspeedIndicator()

> **AirspeedIndicator**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/airspeed-indicator/airspeed-indicator.tsx:210](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/airspeed-indicator/airspeed-indicator.tsx#L210)

Round pointer gauge (airspeed / generic telemetry dial).

## Parameters

### \_\_namedParameters

`Readonly`\<[`AirspeedIndicatorProps`](../interfaces/AirspeedIndicatorProps)\>

## Returns

`Element`

## Example

```tsx
<AirspeedIndicator
  speed={120}
  maxSpeed={200}
  bands={[{ from: 40, to: 140, tone: "normal" }, { from: 140, to: 180, tone: "caution" }]}
  redline={180}
/>
```
