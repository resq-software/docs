# Function: ThrusterRing()

> **ThrusterRing**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/thruster-ring/thruster-ring.tsx:213](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/thruster-ring/thruster-ring.tsx#L213)

Radial per-thruster output display with saturation callout.

## Parameters

### \_\_namedParameters

`Readonly`\<[`ThrusterRingProps`](../interfaces/ThrusterRingProps)\>

## Returns

`Element`

## Example

```tsx
<ThrusterRing
  thrusters={[
    { angle: 45, label: "VR", output: -0.82 },
    { angle: 315, label: "VL", output: 0.64 },
  ]}
  className="size-64"
/>
```
