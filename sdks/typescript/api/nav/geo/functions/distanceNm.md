# Function: distanceNm()

> **distanceNm**(`from`, `to`): `number`

Defined in: [geo.ts:108](https://github.com/resq-software/npm/blob/@resq-systems/nav@0.2.1/packages/nav/src/geo.ts#L108)

Great-circle distance between two positions, in nautical miles.

## Parameters

### from

[`LatLon`](../interfaces/LatLon)

### to

[`LatLon`](../interfaces/LatLon)

## Returns

`number`

## Example

```ts
distanceNm({ latitude: 0, longitude: 0 }, { latitude: 1, longitude: 0 }); // ≈ 60
```
