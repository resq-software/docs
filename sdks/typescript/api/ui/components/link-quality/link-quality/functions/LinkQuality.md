# Function: LinkQuality()

> **LinkQuality**(`__namedParameters`): `Element`

Defined in: [packages/ui/src/components/link-quality/link-quality.tsx:198](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/components/link-quality/link-quality.tsx#L198)

Link and GNSS health.

## Parameters

### \_\_namedParameters

`Readonly`\<[`LinkQualityProps`](../interfaces/LinkQualityProps)\>

## Returns

`Element`

## Example

```tsx
<LinkQuality rssi={-72} lossPercent={1.4} latencyMs={45} fix="rtk" satellites={18} hdop={0.8} />
```
