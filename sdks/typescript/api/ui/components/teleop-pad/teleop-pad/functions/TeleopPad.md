# Function: TeleopPad()

> **TeleopPad**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/teleop-pad/teleop-pad.tsx:216](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/teleop-pad/teleop-pad.tsx#L216)

Two-axis teleoperation command pad.

## Parameters

### \_\_namedParameters

`Readonly`\<[`TeleopPadProps`](../interfaces/TeleopPadProps)\>

## Returns

`Element`

## Example

```tsx
<TeleopPad
  linearScale={1.5}
  angularScale={2}
  onChange={(v) => publish({ linear: { x: v.linear * 1.5 }, angular: { z: v.angular * 2 } })}
  className="size-64"
/>
```
