# Function: distanceNm()

> **distanceNm**(`from`, `to`): `number`

Defined in: packages/nav/lib/geo.d.ts:41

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
