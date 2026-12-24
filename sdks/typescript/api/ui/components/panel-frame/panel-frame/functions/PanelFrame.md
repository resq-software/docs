# Function: PanelFrame()

> **PanelFrame**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/panel-frame/panel-frame.tsx:82](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/panel-frame/panel-frame.tsx#L82)

Shared chrome for a console panel.

## Parameters

### \_\_namedParameters

`Readonly`\<[`PanelFrameProps`](../interfaces/PanelFrameProps)\>

## Returns

`Element`

## Example

```tsx
<PanelFrame title="Depth" priority="primary" stale={isStale(t, now)}>
  <DepthGauge depth={12.4} seabed={16} />
</PanelFrame>
```
