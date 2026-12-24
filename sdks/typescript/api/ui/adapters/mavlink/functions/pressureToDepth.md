# Function: pressureToDepth()

> **pressureToDepth**(`pressureHpa`, `options?`): `number`

Defined in: [packages/ui/src/adapters/mavlink.ts:172](https://github.com/resq-software/npm/blob/@resq-systems/ui@0.43.1/packages/ui/src/adapters/mavlink.ts#L172)

Absolute pressure → depth below the surface, in metres.

`depth = (P − P₀) / (ρ g)`, with pressures converted from hectopascals to
pascals. Roughly 10 m per bar in seawater.

## Parameters

### pressureHpa

`number`

### options?

`Readonly`\<[`DepthFromPressureOptions`](../interfaces/DepthFromPressureOptions)\> = `{}`

## Returns

`number`

## Example

```ts
pressureToDepth(2013.25);                        // ≈ 9.95 m of seawater
pressureToDepth(2013.25, { waterDensity: 1000 }); // ≈ 10.2 m of fresh water
```
