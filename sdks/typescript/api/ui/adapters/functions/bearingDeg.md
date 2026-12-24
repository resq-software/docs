# Function: bearingDeg()

> **bearingDeg**(`from`, `to`): `number`

Defined in: packages/nav/lib/geo.d.ts:51

Initial great-circle bearing from one position to another, in degrees
clockwise from true north.

## Parameters

### from

[`LatLon`](../interfaces/LatLon)

### to

[`LatLon`](../interfaces/LatLon)

## Returns

`number`

## Example

```ts
bearingDeg({ latitude: 0, longitude: 0 }, { latitude: 1, longitude: 0 }); // 0
```
